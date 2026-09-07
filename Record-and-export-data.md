# Record and export data

KAT records observations under a String system ID and monotonically allocated run number.

## Recording sequence

1. Define the system ID as a J4 String constant.
2. Allocate a run number once.
3. Create the experiment and check its Boolean result.
4. Select the system and run with `ed-settings`.
5. Build consistently shaped J4 Records.
6. Insert observations with `ed-insert`.
7. Keep environment and calibration changes in Environment Records.

## Export

1. Choose **File → Export Data…**.
2. Select the system-and-run pair.
3. Confirm the description and row count.
4. Save the CSV file.
5. Check headings, units, row order and sample count before analysis.

See [K4 Book, Chapter 19](https://k4book.online/chapter-19/) and [Chapter 21](https://k4book.online/chapter-21/).

