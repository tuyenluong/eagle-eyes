---
Creation_date: 2026-11-30 00:30
Modification_date: Monday 30th November 2026 00:30:00
Indexes:
  - "[[gpu_inference_workers]]"
---

----

# Model module process: sources & takeaways

## Videos

### How to Train YOLO Object Detection Models in Google Colab (YOLO26, YOLO11, YOLOv8), by Edje Electronics

https://www.youtube.com/watch?v=r0RspiLG260

Process takeaways (tools aside):

- The workflow is: gather images → label → export in the training format → split train / validation → choose model size and settings → train → check metrics → test on new images → run locally in an application
- 100–200 images is a reasonable start for a proof of concept; images must show the objects in the backgrounds, angles and lighting the real application will see
- Choose the smallest model that meets the speed requirement while staying accurate enough; a mid-small model is a sensible first try
- Use mAP, precision and recall on the validation set after each epoch; mAP should rise then flatten
- If accuracy is poor: first check the dataset for label errors, then train longer or use a larger model
- The video uses a random 90 / 10 train / validation split; for fixed CCTV cameras, split by camera and time instead (see [[module_data_and_annotation_content]])
- A trained model that only draws boxes is not useful yet; value comes from the application logic around it (here, that is the rules engine)

### Build an AI Object Detection System with Python | YOLO-World & OpenCV, by Code with Hassan

https://www.youtube.com/watch?v=eA-Ss5OXzTM

Process takeaways:

- An open-vocabulary detector accepts class names as text, so new object types can be tried without training; this makes it a good first rung of the baseline ladder (see [[module_training_and_evaluation_content]])
- Similar prompts ("glass" vs "drinking glass") can produce overlapping detections; class names must be chosen and tested like an annotation guide
- The confidence threshold trades false detections against missed objects; it should be chosen from data, not left at a default
- FPS and object counts are measured live; speed must be checked on the target hardware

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

## Related

- [[model_module_lifecycle_content]]
