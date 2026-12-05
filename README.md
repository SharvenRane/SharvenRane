<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffb347,33:e07b00,66:b34700,100:8b1a00&height=180&section=header&text=Sharven%20Rane&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=ML%20Engineer%20%7C%20GPU%20Inference%20%7C%20Model%20Compilers%20%7C%20Computer%20Vision&descAlignY=52&descSize=16"/>
</div>

<br/>

I am a Data Scientist at **The Home Depot** in Atlanta, working on supply chain simulation and fulfillment, and an ML engineer focused on GPU inference, model compilers and production computer vision. Before that, at **Vetology**, I deployed 1,000+ production models trained on 8M+ X-rays and processed more than 12 million images, cutting inference latency by 30%. On the side I build TensorRT engines in C++ with custom CUDA kernels, I find and fix correctness bugs in the compilers and converters that ML models run through, and I build **[Truestar](https://github.com/SharvenRane/truestar)**, my own ML framework.

Website and papers: **[sharvenrane.com](https://sharvenrane.com)**

```yaml
currently  : Data Scientist @ The Home Depot, Atlanta
previously : Data Scientist @ Vetology, Chicago
focus      : GPU inference, model compilers and converters, computer vision
also       : medical imaging, model validation
background : MS Data Science, Stevens Institute of Technology
```

<br/>

## Truestar

**[Truestar](https://github.com/SharvenRane/truestar)**: the same answer on every chip. An ML framework with its own front end and typed IR, autodiff, a kernel compiler with GPU kernels in Triton, training, multi GPU parallelism, serving and export to phones and laptops. Every compiled program, training steps included, is checked against float64 on its first call. Apache 2.0, `pip install truestar`.

<br/>

## Open source contributions

Bugs I found with differential testing (thousands of generated models compared before and after conversion or compilation), then fixed with tests. 22 pull requests to 10 projects, 5 merged.

| Project | Contribution | Status |
|---|---|---|
| Triton for Windows | [#70](https://github.com/triton-lang/triton-windows/pull/70): `TRITON_PTXAS_PATH` was ignored on Windows | merged |
| Triton for Windows | [#71](https://github.com/triton-lang/triton-windows/pull/71): bundle ptxas-blackwell so `enable_fp_fusion=False` holds on RTX 50 series GPUs | merged |
| NVIDIA TensorRT (ONNX GraphSurgeon) | [#4940](https://github.com/NVIDIA/TensorRT/pull/4940): constant folding produced invalid models when a tensor fed several Casts | merged |
| NVIDIA TensorRT (ONNX GraphSurgeon) | [#4942](https://github.com/NVIDIA/TensorRT/pull/4942): constant folding silently changed results (10 x 2.5 became 20) and broke comparisons; [issue #4941](https://github.com/NVIDIA/TensorRT/issues/4941) | under review |
| PyTorch Torch-TensorRT | [#5047](https://github.com/pytorch/TensorRT/pull/5047): convert `aten._grouped_mm` when the group offsets are a constant | merged |
| PyTorch torchvision | [#9758](https://github.com/pytorch/vision/pull/9758): Python `roi_align` disagreed with the C++/CUDA kernels for boxes outside the feature map | under review |
| Google LiteRT Torch | [#1467](https://github.com/google-ai-edge/litert-torch/pull/1467), [#1468](https://github.com/google-ai-edge/litert-torch/pull/1468), [#1469](https://github.com/google-ai-edge/litert-torch/pull/1469): the NHWC layout pass sorted, repeated and indexed the wrong axes after a conv | under review |
| Google LiteRT Torch | [#1532](https://github.com/google-ai-edge/litert-torch/pull/1532), [#1533](https://github.com/google-ai-edge/litert-torch/pull/1533), [#1534](https://github.com/google-ai-edge/litert-torch/pull/1534): resize, transposed conv padding and max pool indices that differed from PyTorch | under review |
| Apple coremltools | [#2928](https://github.com/apple/coremltools/pull/2928): constant folding turned `-inf` attention masks into NaN | under review |
| Apple coremltools | [#2936](https://github.com/apple/coremltools/pull/2936): `zeros_like` on a dynamic shape lowered as x minus x, which is NaN for inf input | under review |
| Project MONAI | [MONAILabel #1912](https://github.com/Project-MONAI/MONAILabel/pull/1912): made numpymaxflow optional on Python 3.13+ | merged |

<br/>

## Things I work with

<div align="center">

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

<br/>

## Selected work

> Most of the repos below are clean, tested implementations built to be read and run. Where a project would normally lean on a huge pretrained model or external service, it uses a small stand in so the tests stay offline and honest. Nothing here claims a result a run did not produce.

<table>
<tr>
<td width="50%">

**Medical imaging**

[chest-xray-classification](https://github.com/SharvenRane/chest-xray-classification): multi label chest X-ray classifier, real mean AUC 0.832, with a validation report and an FDA style change control plan

[medical-image-segmentation](https://github.com/SharvenRane/medical-image-segmentation): UNet++ and DeepLabV3+ with a Dice plus BCE loss

[tumor-grading](https://github.com/SharvenRane/tumor-grading): a PathMNIST tissue classifier, real validation accuracy near 0.92

[dicom-toolkit](https://github.com/SharvenRane/dicom-toolkit): DICOM windowing, Hounsfield rescaling, and normalization, tested against the pydicom samples

</td>
<td width="50%">

**Validation and governance**

[model-monitoring](https://github.com/SharvenRane/model-monitoring): drift detection with PSI, the KS test, and chi square

[medical-uncertainty-estimation](https://github.com/SharvenRane/medical-uncertainty-estimation): Monte Carlo Dropout and conformal prediction with coverage guarantees

[medical-explainability](https://github.com/SharvenRane/medical-explainability): Grad-CAM, Grad-CAM++, and occlusion sensitivity side by side

[ci-cd-for-ml](https://github.com/SharvenRane/ci-cd-for-ml): a CI pipeline that trains, tests, and gates on a quality bar

</td>
</tr>
<tr>
<td width="50%">

**Self supervised and foundation models**

[ssl-comparison](https://github.com/SharvenRane/ssl-comparison): SimCLR pretraining compared by a shared linear probe

[mae-pretraining](https://github.com/SharvenRane/mae-pretraining): a Masked Autoencoder from scratch

[medical-foundation-model](https://github.com/SharvenRane/medical-foundation-model): a small self supervised encoder pretrained on MedMNIST with linear probing

[ijepa-implementation](https://github.com/SharvenRane/ijepa-implementation): the core I-JEPA masking, predictor, and EMA target mechanics

</td>
<td width="50%">

**GPU inference and deployment**

[tensorrt-optimization](https://github.com/SharvenRane/tensorrt-optimization): TensorRT FP16 and INT8 benchmarks, a C++ TensorRT pipeline with custom CUDA preprocessing kernels, and Nsight profiles

[deepstream-video-analytics](https://github.com/SharvenRane/deepstream-video-analytics): DeepStream 9.1 multi stream detection and tracking, 1 to 16 streams at FP32, FP16 and INT8

[kidney-tumor-ct-segmentation](https://github.com/SharvenRane/kidney-tumor-ct-segmentation): MONAI 3D CT segmentation with TensorRT FP16 deployment evaluated at the validated Dice

[onnx-deployment](https://github.com/SharvenRane/onnx-deployment): ONNX export with parity checks, served on Kubernetes and measured under load

</td>
</tr>
</table>

<br/>

## More repos by area

<details>
<summary>Medical and pathology</summary>
<br/>

[cancer-survival-prediction](https://github.com/SharvenRane/cancer-survival-prediction) · [survival-prediction-imaging](https://github.com/SharvenRane/survival-prediction-imaging) · [weakly-supervised-pathology](https://github.com/SharvenRane/weakly-supervised-pathology) · [cell-segmentation](https://github.com/SharvenRane/cell-segmentation) · [pathology-foundation-models](https://github.com/SharvenRane/pathology-foundation-models) · [whole-slide-image-pipeline](https://github.com/SharvenRane/whole-slide-image-pipeline) · [stain-normalization](https://github.com/SharvenRane/stain-normalization) · [medical-image-augmentation](https://github.com/SharvenRane/medical-image-augmentation) · [federated-learning-medical](https://github.com/SharvenRane/federated-learning-medical)

</details>

<details>
<summary>Self supervised, multimodal, and foundation</summary>
<br/>

[contrastive-learning-methods](https://github.com/SharvenRane/contrastive-learning-methods) · [linear-probing-benchmark](https://github.com/SharvenRane/linear-probing-benchmark) · [dinov2-finetuning](https://github.com/SharvenRane/dinov2-finetuning) · [clip-finetuning](https://github.com/SharvenRane/clip-finetuning) · [image-text-retrieval](https://github.com/SharvenRane/image-text-retrieval) · [multimodal-embeddings](https://github.com/SharvenRane/multimodal-embeddings) · [visual-rag](https://github.com/SharvenRane/visual-rag) · [llava-medical-vqa](https://github.com/SharvenRane/llava-medical-vqa) · [vlm-comparison](https://github.com/SharvenRane/vlm-comparison)

</details>

<details>
<summary>Generative models</summary>
<br/>

[diffusion-transformer](https://github.com/SharvenRane/diffusion-transformer) · [diffusion-math-walkthrough](https://github.com/SharvenRane/diffusion-math-walkthrough) · [controlnet-finetuning](https://github.com/SharvenRane/controlnet-finetuning) · [dreambooth-finetuning](https://github.com/SharvenRane/dreambooth-finetuning) · [image-editing-with-diffusion](https://github.com/SharvenRane/image-editing-with-diffusion) · [medical-image-synthesis](https://github.com/SharvenRane/medical-image-synthesis) · [gan-progression](https://github.com/SharvenRane/gan-progression)

</details>

<details>
<summary>Detection, tracking, and video</summary>
<br/>

[open-vocabulary-detection](https://github.com/SharvenRane/open-vocabulary-detection) · [multi-object-tracking](https://github.com/SharvenRane/multi-object-tracking) · [sam2-finetuning](https://github.com/SharvenRane/sam2-finetuning) · [sam2-video-tracking](https://github.com/SharvenRane/sam2-video-tracking) · [action-recognition](https://github.com/SharvenRane/action-recognition) · [temporal-action-localization](https://github.com/SharvenRane/temporal-action-localization) · [video-anomaly-detection](https://github.com/SharvenRane/video-anomaly-detection) · [video-object-tracking](https://github.com/SharvenRane/video-object-tracking)

</details>

<details>
<summary>3D, sensors, and remote sensing</summary>
<br/>

[lidar-object-detection](https://github.com/SharvenRane/lidar-object-detection) · [3d-object-detection](https://github.com/SharvenRane/3d-object-detection) · [3d-scene-reconstruction](https://github.com/SharvenRane/3d-scene-reconstruction) · [depth-estimation](https://github.com/SharvenRane/depth-estimation) · [occupancy-prediction](https://github.com/SharvenRane/occupancy-prediction) · [multi-sensor-fusion](https://github.com/SharvenRane/multi-sensor-fusion) · [optical-flow](https://github.com/SharvenRane/optical-flow) · [pose-estimation-6dof](https://github.com/SharvenRane/pose-estimation-6dof) · [satellite-foundation-model](https://github.com/SharvenRane/satellite-foundation-model)

</details>

<details>
<summary>Efficient models and edge</summary>
<br/>

[model-compression](https://github.com/SharvenRane/model-compression) · [tensorrt-optimization](https://github.com/SharvenRane/tensorrt-optimization) · [onnx-deployment](https://github.com/SharvenRane/onnx-deployment) · [quantization-aware-training](https://github.com/SharvenRane/quantization-aware-training) · [knowledge-distillation](https://github.com/SharvenRane/knowledge-distillation) · [edge-vision-pipeline](https://github.com/SharvenRane/edge-vision-pipeline) · [real-time-segmentation](https://github.com/SharvenRane/real-time-segmentation)

</details>

<details>
<summary>MLOps and infrastructure</summary>
<br/>

[ml-project-template](https://github.com/SharvenRane/ml-project-template) · [distributed-training](https://github.com/SharvenRane/distributed-training) · [triton-inference-server](https://github.com/SharvenRane/triton-inference-server) · [experiment-tracking](https://github.com/SharvenRane/experiment-tracking) · [feature-store](https://github.com/SharvenRane/feature-store) · [data-versioning](https://github.com/SharvenRane/data-versioning)

</details>

<details>
<summary>Agentic</summary>
<br/>

[vision-agent](https://github.com/SharvenRane/vision-agent) · [medical-diagnosis-agent](https://github.com/SharvenRane/medical-diagnosis-agent) · [auto-image-annotator](https://github.com/SharvenRane/auto-image-annotator) · [image-search-engine](https://github.com/SharvenRane/image-search-engine) · [multi-agent-ml-experiments](https://github.com/SharvenRane/multi-agent-ml-experiments)

</details>

<details>
<summary>Fundamentals and from scratch</summary>
<br/>

[transformer-from-scratch](https://github.com/SharvenRane/transformer-from-scratch) · [diffusion-model-from-scratch](https://github.com/SharvenRane/diffusion-model-from-scratch) · [autograd-engine](https://github.com/SharvenRane/autograd-engine) · [yolo-benchmark](https://github.com/SharvenRane/yolo-benchmark) · 
[vision-transformer-from-scratch](https://github.com/SharvenRane/vision-transformer-from-scratch) · [backpropagation-from-scratch](https://github.com/SharvenRane/backpropagation-from-scratch) · [positional-encoding-variants](https://github.com/SharvenRane/positional-encoding-variants) · [loss-functions-explained](https://github.com/SharvenRane/loss-functions-explained) · [paper-implementations](https://github.com/SharvenRane/paper-implementations)

</details>

<br/>

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sharven-rane/)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sharvenrane7@gmail.com)

<img src="https://komarev.com/ghpvc/?username=SharvenRane&label=Profile%20views&color=0e75b6&style=flat"/>

</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffb347,33:e07b00,66:b34700,100:8b1a00&height=100&section=footer"/>
</div>
