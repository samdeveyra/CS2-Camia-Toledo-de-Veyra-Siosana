BEGIN COURTGEAR_SYSTEM

// ==========================================
// 1. INITIALIZATION (Hexagon / Preparation)
// ==========================================
DECLARE asset_ids[150], categories[150], statuses[150], conditions[150]
DECLARE borrowers[150], deadlines[150], history[150]

DECLARE student_ids[600], student_clearances[600]

DECLARE queue_student[150], queue_item_index[150], queue_deadline[150]

DECLARE stack_item_idx[200], stack_prev_status[200]
DECLARE stack_prev_cond[200], stack_prev_borrower[200]

SET item_count = 5
SET student_count = 0
SET q_front = 0
SET q_rear = 0
SET stack_top = -1

// Seed initial 5 equipment items (indices 0 to 4)
SEED asset_ids[0..4] = ["BB-01", "BB-02", "VB-01", "BR-01", "BR-02"]
SEED categories[0..4], statuses[0..4], conditions[0..4]
SET main_running = TRUE

// ==========================================
// 2. MAIN ROLE SELECTION LOOP
// ==========================================
WHILE main_running == TRUE DO
    DISPLAY "--- COURTGEAR: PE EQUIPMENT SYSTEM ---"
    DISPLAY "1. Student | 2. Gym Staff | 3. Admin | 4. Exit"
    INPUT role

    // ------------------------------------------
    // ROLE 1: STUDENT MENU
    // ------------------------------------------
    IF role == "1" THEN
        INPUT student_id
        SET student_menu = TRUE

        WHILE student_menu == TRUE DO
            DISPLAY "1. View Equipment & Request | 2. Check Clearance | 3. Back"
            INPUT choice

            IF choice == "1" THEN
                // Display all items
                SET i = 0
                WHILE i < item_count DO
                    PRINT asset_ids[i], categories[i], statuses[i], conditions[i]
                    SET i = i + 1
                END WHILE

                // Linear search for requested item
                INPUT wanted_id
                SET found_index = -1
                SET i = 0
                WHILE i < item_count DO
                    IF asset_ids[i] == wanted_id THEN
                        SET found_index = i
                    END IF
                    SET i = i + 1
                END WHILE

                // Validation & Enqueue
                IF found_index == -1 THEN
                    PRINT "Item not found."
                ELSE IF statuses[found_index] != "Available" THEN
                    PRINT "Sorry, that item is not available."
                ELSE IF q_rear >= 150 THEN
                    PRINT "Borrowing queue is full."
                ELSE
                    INPUT return_hour
                    SET queue_student[q_rear]    = student_id
                    SET queue_item_index[q_rear] = found_index
                    SET queue_deadline[q_rear]   = return_hour
                    SET q_rear = q_rear + 1
                    PRINT "Request added to Queue!"
                END IF

            ELSE IF choice == "2" THEN
                SET has_unreturned = FALSE
                SET i = 0
                WHILE i < item_count DO
                    IF borrowers[i] == student_id THEN
                        PRINT asset_ids[i], "Due at hour:", deadlines[i]
                        SET has_unreturned = TRUE
                    END IF
                    SET i = i + 1
                END WHILE

                // Check clearance array or active loans
                IF has_unreturned == TRUE THEN
                    PRINT "PE Clearance Status: HOLD (Return gear first)"
                ELSE
                    PRINT "PE Clearance Status: CLEARED" // (or HOLD if damaged)
                END IF

            ELSE IF choice == "3" THEN
                SET student_menu = FALSE
            END IF
        END WHILE

    // ------------------------------------------
    // ROLE 2: GYM STAFF MENU
    // ------------------------------------------
    ELSE IF role == "2" THEN
        SET staff_menu = TRUE

        WHILE staff_menu == TRUE DO
            DISPLAY "1. Approve Queue | 2. Process Return | 3. Undo | 4. Overdue | 5. Lookup | 6. History | 7. Back"
            INPUT choice

            IF choice == "1" THEN
                IF q_front == q_rear THEN
                    PRINT "No pending requests."
                ELSE
                    SET req_student  = queue_student[q_front]
                    SET idx          = queue_item_index[q_front]
                    SET req_deadline = queue_deadline[q_front]
                    SET q_front      = q_front + 1

                    IF statuses[idx] == "Available" THEN
                        // Push previous state to Undo Stack
                        IF stack_top < 199 THEN
                            SET stack_top = stack_top + 1
                            SET stack_item_idx[stack_top]      = idx
                            SET stack_prev_status[stack_top]   = statuses[idx]
                            SET stack_prev_cond[stack_top]     = conditions[idx]
                            SET stack_prev_borrower[stack_top] = borrowers[idx]
                        END IF

                        SET statuses[idx]  = "Borrowed"
                        SET borrowers[idx] = req_student
                        SET deadlines[idx] = req_deadline
                        APPEND "Borrowed by " + req_student TO history[idx]
                        // Register/update student clearance to HOLD
                    ELSE
                        PRINT "Item no longer available."
                    END IF
                END IF

            ELSE IF choice == "2" THEN
                INPUT ret_id
                SET idx = -1
                SET i = 0
                WHILE i < item_count DO
                    IF asset_ids[i] == ret_id THEN
                        SET idx = i
                    END IF
                    SET i = i + 1
                END WHILE

                IF idx == -1 OR statuses[idx] != "Borrowed" THEN
                    PRINT "Invalid ID or item is not currently borrowed."
                ELSE
                    INPUT cond // "Good", "Minor Wear", or "Damaged"
                    
                    // Push previous state to Undo Stack
                    IF stack_top < 199 THEN
                        SET stack_top = stack_top + 1
                        SET stack_item_idx[stack_top]      = idx
                        SET stack_prev_status[stack_top]   = statuses[idx]
                        SET stack_prev_cond[stack_top]     = conditions[idx]
                        SET stack_prev_borrower[stack_top] = borrowers[idx]
                    END IF

                    SET old_borrower   = borrowers[idx]
                    SET conditions[idx] = cond
                    IF cond == "Damaged" THEN
                        SET statuses[idx] = "Damaged"
                    ELSE
                        SET statuses[idx] = "Available"
                    END IF

                    SET borrowers[idx] = "None"
                    SET deadlines[idx] = 0
                    APPEND "Returned (" + cond + ")" TO history[idx]
                    // Update old_borrower clearance (CLEARED or HOLD if Damaged)
                END IF

            ELSE IF choice == "3" THEN
                IF stack_top == -1 THEN
                    PRINT "Nothing to undo."
                ELSE
                    SET idx            = stack_item_idx[stack_top]
                    SET statuses[idx]  = stack_prev_status[stack_top]
                    SET conditions[idx] = stack_prev_cond[stack_top]
                    SET borrowers[idx] = stack_prev_borrower[stack_top]
                    SET stack_top      = stack_top - 1
                    PRINT "Last action undone!"
                END IF

            ELSE IF choice == "4" THEN
                INPUT current_hour
                SET i = 0
                WHILE i < item_count DO
                    IF statuses[i] == "Borrowed" AND deadlines[i] < current_hour THEN
                        PRINT "OVERDUE:", asset_ids[i], borrowers[i]
                    END IF
                    SET i = i + 1
                END WHILE

            ELSE IF choice == "5" THEN
                INPUT lookup_id
                // Scan student_ids[0..student_count-1] and print clearance

            ELSE IF choice == "6" THEN
                INPUT hist_id
                // Scan asset_ids[0..item_count-1] and print history[i]

            ELSE IF choice == "7" THEN
                SET staff_menu = FALSE
            END IF
        END WHILE

    // ------------------------------------------
    // ROLE 3: ADMIN MENU
    // ------------------------------------------
    ELSE IF role == "3" THEN
        SET admin_menu = TRUE

        WHILE admin_menu == TRUE DO
            DISPLAY "1. Add New Equipment | 2. View Summary Report | 3. Back"
            INPUT choice

            IF choice == "1" THEN
                IF item_count >= 150 THEN
                    PRINT "Inventory storage is full."
                ELSE
                    INPUT new_id, new_cat
                    SET asset_ids[item_count]  = new_id
                    SET categories[item_count] = new_cat
                    SET statuses[item_count]   = "Available"
                    SET conditions[item_count] = "Good"
                    SET borrowers[item_count]  = "None"
                    SET deadlines[item_count]  = 0
                    SET history[item_count]    = ""
                    SET item_count = item_count + 1
                    PRINT "Added to inventory!"
                END IF

            ELSE IF choice == "2" THEN
                SET avail = 0, borrowed = 0, damaged = 0
                SET i = 0
                WHILE i < item_count DO
                    IF statuses[i] == "Available" THEN
                        SET avail = avail + 1
                    ELSE IF statuses[i] == "Borrowed" THEN
                        SET borrowed = borrowed + 1
                    ELSE IF statuses[i] == "Damaged" THEN
                        SET damaged = damaged + 1
                    END IF
                    SET i = i + 1
                END WHILE
                PRINT "Total:", item_count, "Available:", avail, "Borrowed:", borrowed, "Damaged:", damaged

            ELSE IF choice == "3" THEN
                SET admin_menu = FALSE
            END IF
        END WHILE

    // ------------------------------------------
    // ROLE 4: EXIT SYSTEM
    // ------------------------------------------
    ELSE IF role == "4" THEN
        SET main_running = FALSE
    END IF
END WHILE

END COURTGEAR_SYSTEM
