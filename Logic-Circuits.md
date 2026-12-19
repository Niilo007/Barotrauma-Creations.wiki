--------------------------------------------------------------------------------------------

## 4-Channel Or

### Traditional

```mermaid
flowchart LR
    Input_1@{ shape: lean-r, label: "Input 1" }
    Input_2@{ shape: lean-r, label: "Input 2" }
    Input_3@{ shape: lean-r, label: "Input 3" }
    Input_4@{ shape: lean-r, label: "Input 4" }
    Input_1--Signal_In_1-->Or_1
    Input_2--Signal_In_2-->Or_1
    Input_3--Signal_In_1-->Or_2
    Input_4--Signal_In_2-->Or_2
    Or_1@{ shape: delay }
    Or_1--Signal_Out -> Signal_In_1-->Or_3
    Or_2@{ shape: delay }
    Or_2--Signal_Out -> Signal_In_2-->Or_3
    Or_3@{ shape: delay }
    Or_3--Signal_Out-->Output_1
    Output_1@{ shape: lean-l, label: "Output 1" }
```

### Compacted

```mermaid
flowchart LR
    Input_1@{ shape: lean-r, label: "Input 1" }
    Input_2@{ shape: lean-r, label: "Input 2" }
    Input_3@{ shape: lean-r, label: "Input 3" }
    Input_4@{ shape: lean-r, label: "Input 4" }
    Input_1--Signal_In_1-->Or_1
    Input_2--Signal_In_2-->Or_1
    Input_3--Signal_In_1-->Or_2
    Input_4--Signal_In_2-->Or_2
    Or_1@{ shape: delay }
    Or_2@{ shape: delay }
    Or_1--Signal_Out -> Set_FalseOutput-->Or_2
    Or_2--Signal_Out-->Output_1
    Output_1@{ shape: lean-l, label: "Output 1" }
```

--------------------------------------------------------------------------------------------