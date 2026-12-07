# Data Munchkins
## Resource-Efficient Object Detection for Embedded Autonomous Mobile Robots

### Project Overview
This project investigates the trade-offs between object detection accuracy and computational efficiency for autonomous mobile robots. We utilized the publicly available KITTI dataset to compare YOLOv8n (Nano) and YOLOv8s (Small). We also conduct an ablation controlled study in order to evaluate the impact that input image resolution has on model performance.

**Dataset Sources:**
- [Official KITTI Dataset](https://www.cvlibs.net/datasets/kitti/eval_object.php?obj_benchmark=2d)
- [KITTI Images - Google Drive](https://drive.google.com/file/d/1pSF_KAjXgTGiW4zi9nIThBqa-P0zuQuX/view)
- [KITTI Annotations - Google Drive](https://drive.google.com/file/d/1K03biGCl6oQuH7iacDQeZ5biptuMAPBM/view)
The dataset is automatically extracted and downloaded from Google Drive using 'gdown'.

### Development Environment and Dependencies
The project was originally implemented using Python in Google Colab with an NVIDIA T4 GPU. The complete notebook was also successfully tested using an NVIDIA L4 GPU. Either GPU can be used to execute the notebook, but training times and inference performance may vary depending on the hardware.
Required libraries:
- Ultralytics
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Pillow
- gdown

### Implementation Workflow
1. Download and extract the KITTI dataset.
2. Explore the dataset and object class distribution.
3. Convert the KITTI annotations into YOLO format.
4. Create the training and validation datasets.
5. Train and evaluate YOLOv8n and YOLOv8s.
6. Compare detection accuracy and computational efficiency.
7. Conduct the ablation study
8. Generate tables, graphs, and CSV results.

### Instructions to Run
1. Download `Data_Munchkins.ipynb` from this repository.
2. Open the notebook
3. Navigate to Runtime > Change runtime type.
4. Select a GPU hardware accelerator. (T4 or L4)
5. Execute the notebook cells sequentially.

The original training experiments took approximately 27-28 minutes per model. Additional time is required for dataset preprocessing and the resolution ablation study. Execution time may vary depending on the hardware availability.

### Experimental Results
The original experimental outputs created are available in the `results/` folder. This folder contains a PDF version of the completed Colab notebook. This includes the original tables and visualizations. The ablation study results are contained in the `results/ablation_study/` folder. 

### Limitations

All experiments were conducted with Google Colab rather than directly on robotic hardware. Our results provide a comparative analysis of a model's performance and computational efficiency rather than direct measurements of a live real-world robotic usage.
