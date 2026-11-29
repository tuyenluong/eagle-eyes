---
Creation_date: 2026-11-30 00:30
Modification_date: 2026-11-30
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Sources

## Videos

### How to Train YOLO Object Detection Models in Google Colab (YOLO26, YOLO11, YOLOv8), by Edje Electronics

https://www.youtube.com/watch?v=r0RspiLG260

Process takeaways (tools aside):

- The workflow is: gather images → label → export in the training format → split train / validation → choose model size and settings → train → check metrics → test on new images → run locally in an application
- 100–200 images is a reasonable start for a proof of concept; images must show the objects in the backgrounds, angles and lighting the real application will see
- Choose the smallest model that meets the speed requirement while staying accurate enough; a mid-small model is a sensible first try
- Use mAP, precision and recall on the validation set after each epoch; mAP should rise then flatten
- If accuracy is poor: first check the dataset for label errors, then train longer or use a larger model
- The video uses a random 90 / 10 train / validation split; for fixed CCTV cameras, split by camera and time instead (see [[02 Data and Labeling]])
- A trained model that only draws boxes is not useful yet; value comes from the application logic around it (here, that is the rules engine)

### Build an AI Object Detection System with Python | YOLO-World & OpenCV, by Code with Hassan

https://www.youtube.com/watch?v=eA-Ss5OXzTM

Process takeaways:

- An open-vocabulary detector accepts class names as text, so new object types can be tried without training; this makes it a good first rung of the baseline ladder (see [[03 Training and Evaluation]])
- Similar prompts ("glass" vs "drinking glass") can produce overlapping detections; class names must be chosen and tested like an annotation guide
- The confidence threshold trades false detections against missed objects; it should be chosen from data, not left at a default
- FPS and object counts are measured live; speed must be checked on the target hardware

### How to Train YOLO Segmentation Models with Ultralytics Platform, by Edje Electronics

https://www.youtube.com/watch?v=FNnI-GwlHKo

Process takeaways (see [[Instance Segmentation]]):

- Segmentation models return the outline (mask) of each object, not just a box; useful when shape, area or measurement matters
- 50–100 images is enough for a proof of concept, captured with the same camera, perspective and lighting as the real application, with objects in varied positions and combinations; capture every lighting condition the model will meet
- Mask labelling is slow; AI-assisted annotation (a promptable segmentation model proposing a mask from one click) and pre-labels from an earlier model version speed it up, but every proposal is checked and corrected
- Masks must hug the visible object; occluding objects are left out of the outline
- Pick the largest model that still meets the speed requirement; resolution trades speed against accuracy
- Watch loss (should fall) and mAP (should rise) during training, then test on new images before deploying
- Keep model versions named and tracked; value comes from logic built on the masks (the video's example turns masks into size and weight estimates)

## Written sources

- Google, *Rules of Machine Learning: Best Practices for ML Engineering*: launch without ML if possible, keep the first model simple, get the pipeline and metrics right first. https://developers.google.com/machine-learning/guides/rules-of-ml
- Google Cloud, *MLOps: Continuous delivery and automation pipelines in machine learning*: maturity levels, continuous training, monitoring. https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
- ml-ops.org, *MLOps Principles*: versioning of data, model and code; testing; monitoring; reproducibility. https://ml-ops.org/content/mlops-principles
- Studer et al., *Towards CRISP-ML(Q): A Machine Learning Process Model with Quality Assurance Methodology* (2020): phases with quality gates. https://arxiv.org/abs/2003.05155
- Mitchell et al., *Model Cards for Model Reporting* (2019). https://arxiv.org/abs/1810.03993
- Gebru et al., *Datasheets for Datasets* (2018). https://arxiv.org/abs/1803.09010
- Sculley et al., *Hidden Technical Debt in Machine Learning Systems* (NeurIPS 2015). https://papers.nips.cc/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html
- Breck et al., *The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction* (2017). https://research.google/pubs/the-ml-test-score-a-rubric-for-ml-production-readiness-and-technical-debt-reduction/
- Data-Centric AI resource hub. https://datacentricai.org/
- Ultralytics guides on the steps of a computer vision project, defining project goals, data collection and annotation, model evaluation, and monitoring and maintenance:
  - https://docs.ultralytics.com/guides/steps-of-a-cv-project/
  - https://docs.ultralytics.com/guides/defining-project-goals/
  - https://docs.ultralytics.com/guides/data-collection-and-annotation/
  - https://docs.ultralytics.com/guides/model-evaluation-insights/
  - https://docs.ultralytics.com/guides/model-monitoring-and-maintenance/

## Instance segmentation sources

- He et al., *Mask R-CNN* (2017): detector with a parallel mask head. https://arxiv.org/abs/1703.06870
- Bolya et al., *YOLACT: Real-time Instance Segmentation* (2019): prototype masks for real-time speed. https://arxiv.org/abs/1904.02689
- Kirillov et al., *Panoptic Segmentation* (2018): how semantic, instance and panoptic tasks relate. https://arxiv.org/abs/1801.00868
- Lin et al., *Microsoft COCO: Common Objects in Context* (2014), and the COCO evaluation metrics (box and mask AP). https://arxiv.org/abs/1405.0312 and https://cocodataset.org/#detection-eval
- Kirillov et al., *Segment Anything* (2023): promptable segmentation, used for model-assisted mask labelling. https://arxiv.org/abs/2304.02643
- Ravi et al., *SAM 2: Segment Anything in Images and Videos* (2024). https://arxiv.org/abs/2408.00714
- Ultralytics, *Instance Segmentation* task docs. https://docs.ultralytics.com/tasks/segment/

## Vision task sources (Ultralytics docs)

Used for task outputs, label formats, metrics and the size / speed ordering in [[Choosing a Task]] and the task notes.

- Tasks overview: https://docs.ultralytics.com/tasks/
- Object detection: https://docs.ultralytics.com/tasks/detect/ ; dataset format: https://docs.ultralytics.com/datasets/detect/
- Instance segmentation: https://docs.ultralytics.com/tasks/segment/ ; dataset format: https://docs.ultralytics.com/datasets/segment/
- Semantic segmentation: https://docs.ultralytics.com/tasks/semantic/ ; dataset format: https://docs.ultralytics.com/datasets/semantic/
- Image classification: https://docs.ultralytics.com/tasks/classify/ ; dataset format: https://docs.ultralytics.com/datasets/classify/
- Pose estimation: https://docs.ultralytics.com/tasks/pose/ ; dataset format: https://docs.ultralytics.com/datasets/pose/
- Oriented bounding boxes: https://docs.ultralytics.com/tasks/obb/ ; dataset format: https://docs.ultralytics.com/datasets/obb/
- Depth estimation: https://docs.ultralytics.com/tasks/depth/ ; dataset format: https://docs.ultralytics.com/datasets/depth/
- Multi-object tracking mode: https://docs.ultralytics.com/modes/track/
- Train, validation and benchmark modes: https://docs.ultralytics.com/modes/train/ , https://docs.ultralytics.com/modes/val/ , https://docs.ultralytics.com/modes/benchmark/
- Datasets overview: https://docs.ultralytics.com/datasets/
- Performance metrics (mAP, IoU, precision, recall, F1, interpretation cases): https://docs.ultralytics.com/guides/yolo-performance-metrics/

## Related

- [[Choosing a Task]]
- [[Model Lifecycle]]
