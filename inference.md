#  Inference

## Overall Comparison

| Model       | Workload (GOP) | HW Runtime (ms) | DPU Efficiency | Avg. Bandwidth (MB/s) |
| ----------- | -------------: | --------------: | -------------: | --------------------: |
| YOLOv2      |         34.082 |          33.725 |          82.2% |              2319.663 |
| YOLOv3      |         65.496 |          67.050 |          79.5% |              2173.515 |
| YOLOv4      |        122.172 |         119.191 |          83.4% |              2544.410 |
| YOLOv5-Nano |          4.488 |           7.051 |          51.8% |              4254.712 |
| YOLOv6      |         81.415 |          74.955 |      **88.4%** |              2096.576 |
| YOLOX-Nano  |      **0.949** |       **3.560** |          21.7% |              2224.293 |

## Best Model for Edge Deployment

For the **KV260 DPU and INT8 deployment scenario**, **YOLOv5-Nano provides the strongest overall balance** among the models profiled.

The model has a relatively small **4.488 GOP** workload and achieves a **7.051 ms DPU hardware runtime**, while maintaining **51.8% DPU efficiency**. This places it between the extremely lightweight YOLOX-Nano and the considerably heavier YOLOv2, YOLOv3, YOLOv4, and YOLOv6 models.

The choice of **INT8 quantization** is important for this FPGA-DPU deployment. The DPU is designed around quantized integer computation, making INT8 a practical execution format for neural-network acceleration on the KV260. FP32 models introduce a significant deployment limitation because the DPU cannot efficiently execute the full FP32 neural-network workload in the same manner as the quantized INT8 graph. Quantizing the models to INT8 therefore allows the neural-network computation to be mapped to the DPU and executed as an accelerator workload.

Within this INT8 deployment context, YOLOv5-Nano offers a useful compromise between **model size, DPU latency, and accelerator utilization**.

## Fastest and Lightest Model

**YOLOX-Nano is the fastest and lightest model in the profiling results.**

| Metric            |    YOLOX-Nano |
| ----------------- | ------------: |
| Workload          | **0.949 GOP** |
| HW Runtime        |  **3.560 ms** |
| Weight/Bias Load  |  **0.861 MB** |
| Feature Map Load  |  **4.284 MB** |
| Feature Map Store |  **2.774 MB** |
| DPU Efficiency    |         21.7% |

With only **0.949 GOP** of workload and **3.560 ms** of DPU hardware runtime, YOLOX-Nano has the smallest computational footprint and the lowest DPU latency among the evaluated models.

The trade-off is its **21.7% DPU efficiency**. Its small workload does not utilize the available DPU compute resources as effectively as the larger models.

Therefore:

> **YOLOX-Nano is the preferred choice when minimum latency and minimum computational footprint are the primary requirements.**

## DPU Utilization

If the objective is instead to maximize utilization of the available DPU compute resources, **YOLOv6 performs best**.

```text
YOLOv6       → 88.4%
YOLOv4       → 83.4%
YOLOv2       → 82.2%
YOLOv3       → 79.5%
YOLOv5-Nano  → 51.8%
YOLOX-Nano   → 21.7%
```

YOLOv6 achieves the highest measured DPU efficiency at **88.4%**, although this comes with a substantially larger **81.415 GOP** workload and **74.955 ms** hardware runtime.

This shows that higher DPU utilization does not necessarily correspond to lower latency.

## Conclusions

The profiling results show three distinct deployment choices:

**Best overall balance → YOLOv5-Nano**

With **4.488 GOP**, **7.051 ms** DPU runtime, and **51.8% efficiency**, YOLOv5-Nano provides the most practical balance between computational cost, latency, and DPU utilization for INT8 edge deployment on the KV260.

**Fastest and lightest → YOLOX-Nano**

At **0.949 GOP** and **3.560 ms**, YOLOX-Nano is the best option when minimum latency and computational footprint are the primary goals. Its lower **21.7% efficiency** is the main trade-off.

**Highest DPU utilization → YOLOv6**

YOLOv6 achieves the highest DPU efficiency at **88.4%**, demonstrating strong utilization of the available accelerator resources, but requires substantially more computation and therefore has higher latency.

The results ultimately demonstrate the trade-off between **model complexity, DPU utilization, latency, and memory behavior** in INT8 FPGA-based AI deployment. Quantization to INT8 is a key step in making these YOLO models suitable for practical DPU execution on the KV260, where FP32 execution presents a barrier to efficient DPU acceleration.

> **For this KV260 deployment, YOLOv5-Nano represents the best overall balance, YOLOX-Nano the fastest lightweight option, and YOLOv6 the most efficiently utilized DPU workload.**
