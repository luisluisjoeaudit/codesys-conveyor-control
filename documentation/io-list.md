# I/O List

## Overview

This document lists the variables used in my CODESYS conveyor control project. Variables are grouped under operator inputs, sensor inputs, simulated outputs, and internal variables.

## 1. Operator and Sensor Inputs

| Variable | Expected Type | Purpose |
|---|---|---|
| `Start_PB` | BOOL | Requests conveyor startup. |
| `Stop_PB` | BOOL | Requests a normal conveyor stop. |
| `E_Stop_PB` | BOOL | Simulated emergency-stop input. |
| `Safety_SW` | BOOL | Represents the safety switch status. |
| `Product_Sensor` | BOOL | Detects products passing the conveyor. |
| `Batch_Reset_PB` | BOOL | Requests a manual reset of the batch counter. |

## 2. Outputs

| Variable | Expected Type | Purpose |
|---|---|---|
| `Siren_Output` | BOOL | Controls the startup warning siren. |
| `Shutdown_Siren` | BOOL | Controls the shutdown warning siren. |
| `Conveyer_Motor_Start` | BOOL | Represents the internal conveyor motor start command. |
| `Conveyer_Motor_OFF` | BOOL | Represents the internal conveyor motor stop state. |
| `Motor_Start_Indication_Light` | BOOL | Indicates the programmed conveyor startup condition. |
| `Motor_OFF_Indication_Light` | BOOL | Indicates the programmed conveyor stopped condition. |
| `Batch_Complete_Indication` | BOOL | Indicates that the product counter has reached its preset. |
| `Quota_Complete_Indication` | BOOL | Indicates that the required production batch quota has been reached. |

## 3. Internal Variables and Function Blocks

| Variable | Expected Type | Purpose |
|---|---|---|
| `System_Run` | BOOL | Maintains the startup/run state. |
| `System_Stop` | BOOL | Maintains the shutdown state. |
| `PC_Reset` | BOOL | Provides the automatic product counter reset signal. |
| `Startup_Timer` | TON instance | Provides the startup delay. |
| `Stop_Timer` | TON instance | Timer instance for the stop sequence. |
| `Shutdown_Timer` | TON instance | Provides the shutdown delay. |
| `Batch_TON_Indication` | TON instance | Controls the duration of the batch completion indication and automatic product counter reset sequence. |
| `Product_Counter` | CTU instance | Counts detected products toward the preset value for each batch. |
| `Batch_Counter` | CTU instance | Counts completed production batches toward the required production quota. |

## 4. Configuration

| Setting | Value |
|---|---|
| Startup delay | 5 seconds |
| Normal-stop delay | 5 seconds |
| Product-counter preset | 10 |
| Product-counter reset sequence | 3 seconds |
| Batch-counter preset | Configurable production quota |
| Batch-counter reset | Manual reset using `Batch_Reset_PB` |



