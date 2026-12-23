# Testing and Verification

## Test Environment

- **IDE:** CODESYS V3.5 SP22 Patch 2
- **Controller:** CODESYS Control Win V3 x64 simulation
- **Language:** Ladder Diagram (LD)

# Startup and Shutdown Sequence

## Startup Sequence

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| ST-01 | Press and release Start briefly. | Startup sequence remains active after the button is released. | Success | Tested |
| ST-02 | Observe the startup warning interval. | Siren remains active during the intended five-second interval. | Success | Tested |
| ST-03 | Observe timer completion. | Siren turns off and the motor command activates when all required conditions are satisfied. | Fail | Tested |
| ST-04 | Activate the simulated emergency-stop input during startup. | Motor command is disabled without waiting for the startup timer. | Success | Tested |

## Normal Stop Sequence

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| NS-01 | Press and release Stop briefly. | Normal-stop sequence continues after the button is released. | Success | Tested |
| NS-02 | Observe the stop warning interval. | Siren follows the intended warning behaviour during the delay. | Success | Tested |
| NS-03 | Observe stop-timer completion. | Motor command turns off after delay. | Success | Tested |
| NS-04 | Press Start while the stop sequence is active. | System follows the explicitly designed behaviour for this situation. | Fail | Tested |
| NS-05 | Activate the simulated emergency-stop input during the stop delay. | Motor command is disabled without waiting for the normal-stop timer. | Success | Tested |

## Issues and Troubleshooting

| Issue | Observed Behaviour | Investigation | Fix | Retest Result |
|---|---|---|---|---|
| Motor ON and OFF variables not responding | .Q should turn "True" for ON and OFF variables, however it did not.| Contacts READ variables, not CHANGE variables, so I added two new rungs so I can change the variables using a output and .q as a input. | Success |

## Testing Notes

Record actual observations, not assumed results.
Mark a test as Passed only after verifying the expected behaviour.
Record failures and retest after making changes.
Include screenshots when they provide useful evidence of the program's state.

- Startup sequence has ran into a problem regarding the indication lights. I have used .Q, so once the TON ends, .Q should be true. 
- The expressions tell us that they are false, disabling our motor indication lights. 

![alt text](../screenshots/Indication_Light_Error.png)

- Contacts should read variables, which means motor ON and OFF are being read as "False". I need to find a way to make them "True" so I decided to make two rungs to make a output for each so once it is read in the next rung it can be turned "True". 

![alt text](../screenshots/Indication_Light_Debug.png)

- The problem has been solved, it was not a matter of incorrect logic but rather a common error found when running the simulation, as I have forgotten to "run" the simulated enviroment. 

# CTU and Sensors

## Product Counter

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| CT-01 | Activate the product sensor once. | Counter increments by one (CV increases by 1). | Complete | Tested |
| CT-02 | Keep the product sensor active. | Counter increments only once while the input remains TRUE. | Complete | Tested |
| CT-03 | Activate the product sensor multiple times. | Counter increments once for each rising edge of the sensor signal. | Complete | Tested |
| CT-04 | Reach the counter preset value of 10. | Counter output (Q) becomes TRUE when CV reaches PV. | Complete | Not Tested |
| CT-05 | Activate the counter reset (PC_Reset). | Counter value (CV) returns to zero and Q becomes FALSE. | Debugged | Tested |
| CT-06 | Increment the counter after resetting. | Counter resumes counting from zero. | Complete | Tested |
| CT-07 | Observe the batch-complete indication. | Batch_Complete_Indication activates when the counter reaches its preset. | Complete | Tested |

- CT-05 required troubleshooting. The .Q CV output is set to 10, and it is expected that it will activate the Batch_Complete_Indication, however the CV instantaneously set back to 0. 

![alt text](../screenshots/CT-05_Debug_Logic.png)

- I suspected that I had accidently created a feedback loop with the bottom rung, so I decided to delete the rung and see what happens. 

![alt text](../screenshots/CT-05_Step.png)

- My suspicons were proven, and it was indeed a problem with the bottom rung, so the CTU is working properly but the logic for my bottom rung is incorrect. 
- The issue was that the CTU resetted without ever activating the Batch_Complete_Indication, which can cause confusion and disorder inside the operations room. 
- I decided to reiterate my design and I decided to add a TON timer. It is preset so that every 3 seconds after the CV has been reached, it will automatically reset the PV. 

![alt text](../screenshots/CT-05_Debugged.png)

- Previously, I noticed that I was missing a variable to physically or automatically "activate" PC_Reset, and I was relying on a coil the whole time. 
- I added a TON preset for 3 seconds and linked PC_Reset as the coil, so the operators can both be notifyed and they do not have to be concerned about clicking a physical button to reset the CTU. This time, everything works accordingly. 
- The Batch_Complete_Indication can now be turned on and can be automatically turned off through PC_Reset, and the CTU can also automatically reset all after three seconds. 

## Batch Counter

## Batch Counter and Production Quota Testing

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| CT-08 | Complete one product batch. | Batch counter increments by one (CV increases by 1). | Complete | Tested |
| CT-09 | Keep the batch-complete indication active. | Batch counter increments only once for the completed batch. | Complete | Tested |
| CT-10 | Complete multiple product batches. | Batch counter increments once for each completed batch. | Complete | Tested |
| CT-11 | Activate the batch counter reset (Batch_Reset_PB). | Batch counter value (CV) returns to zero and Q becomes FALSE. | Complete | Tested |
| CT-12 | Complete batches after resetting the batch counter. | Batch counter resumes counting from zero. | Complete |  Tested |
| CT-13 | Reach the batch counter preset value. | Batch counter output (Q) becomes TRUE when CV reaches PV. | Debugged | Tested |
| CT-14 | Observe the quota-complete indication. | Quota_Complete_Indication activates when the batch counter reaches its preset. | Complete | Tested |
| CT-15 | Continue completing batches after reaching the quota. | Quota-complete indication remains active until the production quota is reset or otherwise cleared by the programmed logic. | Complete | Tested |

![alt text](CT-13_Debugged.png)

- CT-13 original setup had a CTU connected directly to the coil. I believe it was a problem with the rung itself, I was using two different steps and put them togther in one rung. 
- I decided to add a new rung, this time with Batch_Counter.Q connecting directly to Quota_Complete_Indication, this way one rung can count, the other can send the indication light. 

## Batch Production Progress 

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| BP-01 | Set product count to 1 with target 10 | Progress = 10% | 10% | Tested |
| BP-02 | Set product count to 6 with target 10 | Progress = 60% | 60% | Tested |
| BP-03 | Set product count to 0 with target 10 | Progress = 0% | 0% | Passed |
| BP-04 | Set product count to 2 with target 10 | Progress = 20% | 20% | Tested |
| BP-05 | Set product count to 10 with target 10 | Progress = 100% | 100% | Tested |
| BP-06 | Reset product counter | Progress returns to 0% | 0% | Tested |
| BP-07 | Set product target to 0 | No division-by-zero error; progress = 0% | 0% | Tested |
| BP-08 | Set product count above target | Progress remains capped at 100% | 100% | Tested |

- An initial attempt to connect the DIV output directly to the MUL block's EN input resulted in a REAL to BOOL conversion error.
 - The DIV output is a REAL numerical result, while the the MUL EN input requires a BOOL enable signal.
 - Introduced an REAL variable named Division_Result. DIV stores its result in this variable, and MUL reads it as a numerical input on a separate rung.

- The CTU counter values were integers, but the progress calculation required decimal division.
 - Added two INT_TO_REAL conversion blocks to convert Product_Counter.CV and Product_Counter.PV into REAL variables.
 - REAL arithmetic preserves fractional results during division, allowing accurate percentage calculations.

- A product target of zero would make the division calculation invalid.
 - Added a GT comparison checking whether Product_Counter.PV is greater than zero. Its result is stored in Preset_Valid, which controls the DIV and MUL rungs.
 
 ![alt text](/screenshots/Batch_Calculation_Rungs.png)

 ## Quota Implementation 

 | Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| QP-01 | Create the Quota_Progress calculation variables. | All required REAL and BOOL variables are declared correctly. | Five quota-calculation variables were created. | Completed |
| QP-02 | Build the REAL conversion logic. | Batch_Counter.CV and Batch_Counter.PV are converted into REAL values. | Conversion logic was built. | Completed |
| QP-03 | Build the preset-validity check. | Quota calculation is only enabled when Batch_Counter.PV > 0. | Preset-validity logic was built. | Completed |
| QP-04 | Build the percentage calculation. | Converted CV is divided by converted PV, then multiplied by 100. | DIV and MUL logic was built. | Completed |
| QP-05 | Handle an invalid preset. | When Batch_Counter.PV is 0 or less, Quota_Progress is set to 0.0. | MOVE logic was built to write 0.0 when the preset is invalid. | Completed |

## Quota Runtime 

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| QP-06 | Test 2 completed batches out of a quota of 10. | Quota_Progress displays 20%. | Quota_Progress correctly displayed 20%. | Passed |
| QP-07 | Test 5 completed batches out of a quota of 10. | Quota_Progress displays 50%. | Quota_Progress correctly displayed 50%. | Passed |
| QP-08 | Test 8 completed batches out of a quota of 10. | Quota_Progress displays 80%. | Quota_Progress correctly displayed 80%. | Passed |
| QP-09 | Test 10 completed batches out of a quota of 10. | Quota_Progress displays 100%. | Quota_Progress correctly displayed 100%. | Passed |
| QP-10 | Test an invalid quota preset (PV = 0). | Quota_Progress displays 0.0%, and division by zero is prevented. | Quota_Progress correctly returned to 0.0%, with the invalid preset preventing division. | Passed |

- QP-06 encountered a unexpected problem regarding the DIV rung. Batch_Counter.CV is 1, while Batch_counter.CV is 10, therefore once divided it should give me 0.1. 
    - Initally, I thought it was the TON timer lasting too short (reset rung), so I increased it to 8 seconds, however the problem still persisted meaning it was not a problem with my reset. 

    ![alt text](../screenshots/Batch_TON.png)

    - Calculation rungs begun with BC_Valid, however it was deactivated signifying there was a problem came from my Batch_Counter.Q.

    ![alt text](../screenshots/image.png)

    -  Batch_Counter.Q turns on and off temporarily with each completed batch, and the BC_Valid should measure the PV values to ensure we are not dividing by 0. 
    - Batch_Counter.Q was changed to Batch_Counter.PV, which confirmed my expectations. 

    ![alt text](../screenshots/BC_Valid.png)

## Overall Batch Production

| Test ID | Test | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| BP-09 | Allow the Product_Counter to reach its preset target. | Batch completion is indicated when the product target is reached. | Batch completion was correctly indicated. | Passed |
| BP-10 | Verify the completed-batch counter after batch completion. | Batch_Counter increments by exactly one. | Batch_Counter correctly incremented by one for each completed batch. | Passed |
| BP-11 | Verify the active product counter after batch completion. | Product_Counter resets for the next batch without resetting Batch_Counter. | Product_Counter correctly reset while Batch_Counter retained its completed-batch count. | Passed |
| BP-12 | Verify the HMI after batch production. | Current batch progress, completed batches, and quota progress display correctly. | HMI correctly displayed Current Batch: 8, Completed Batches: 2, and the corresponding progress bars. | Passed |
| BP-13 | Complete a second consecutive batch. | Batch_Counter increments again by exactly one, and Quota_Progress updates accordingly. | Consecutive batch completion correctly updated the completed-batch count and quota progress. | Passed |

![alt text](../screenshots/HMI_Test.png)


