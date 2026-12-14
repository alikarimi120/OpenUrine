# 📊 Access to the OpenUrine Dataset

The **OpenUrine Dataset** is a comprehensive collection of urinary sediment microscopy images designed for automated detection and classification using deep learning techniques. This is the first publicly available dataset dedicated to urinary particle detection.

## 📋 Dataset Specification

- **Task:** Detection and classification of urinary sediment particles
- **Imaging modality:** Urinary sediment microscopy
- **Annotations:** Bounding boxes in YOLO format, with class names in `data.yaml`
- **Image formats:** JPG, JPEG, and PNG

---

## 🔬 Dataset Features

- **High clinical diversity:** Images collected from multiple laboratories using various microscope models and smartphone cameras
- **Expert validation:** All annotations performed independently by two experienced clinical biochemistry experts
- **Comprehensive coverage:** 39 particle categories representing the full spectrum of clinical urinalysis
- **Particle diversity:** Categories include cells, casts, crystals, microorganisms, and artifacts
- **Unlabeled data:** Additional microscopy images support self-supervised learning

<p align="center">
  <img src="images/sample.png" alt="Annotated urinary sediment microscopy examples" width="600"><br>
  <em>Examples of urinary sediment images with particle bounding-box annotations from the study.</em>
</p>

---

## 📊 Dataset Statistics

| Dataset Component | Images | Bounding Boxes |
|------------------|--------|----------------|
| Labeled Data     | 790    | 31,285         |
| Unlabeled Data   | 5,640  | ---            |
| **Total**        | **6,430** | **31,285**  |

The local dataset contains the labeled subset: 790 images (475 JPG, 306 PNG, and 9 JPEG) and 790 corresponding annotation files. The annotation files contain 31,285 entries. The 5,640 unlabeled images described above are not present in this copy.

## 🗂️ Dataset Structure

```text
OpenUrine/
├── data.yaml               # 39 class names
└── Data/
    ├── <image_id>.jpg      # Images may also use .jpeg or .png
    ├── <image_id>.txt      # Corresponding bounding-box annotations
    └── ...
```

## 💻 Code & Resources

Sample codes, experimental results, and pre-trained models are described as available in this repository:

**🔗 [OpenUrine repository](https://github.com/alikarimi120/OpenUrine)**

The paper describes an 80:20 patient-level train/test split and five-fold cross-validation. Its proposed detector uses self-supervised reconstruction pretraining, six detection heads, and tiled inference. The local labeled copy is not organized into the paper's train/test splits.

## 📥 How to Access

To request access to the OpenUrine dataset, please complete the following form:

**🔗 [Access Request Form via Google Forms](https://forms.gle/JKgV63B6hdr5XjD29)**

## 🏥 Ethical Considerations

This study was reviewed and approved by the Ethics Committee of Shahid Beheshti University of Medical Sciences (approval code: **IR.SBMU.MSP.REC.1403.318**). All participants provided written informed consent prior to participation. No patient metadata was collected; all samples are fully anonymized and referenced only by randomly assigned identification codes.

---


## 📜 Usage Policy

By submitting the access request form, you agree to:

✅ Use the dataset **solely for academic and non-commercial research purposes**

✅ Properly **cite the related publication** in any resulting research outputs

✅ **Not redistribute** the dataset to third parties without explicit permission

✅ Comply with all **ethical standards and regulations** regarding medical data usage

✅ Acknowledge that all samples are **fully anonymized** with no patient-identifying information

---

## 📧 Official Contact

**Ali Karimi**

School of Electrical and Computer Engineering, College of Engineering, University of Tehran, Tehran, Iran

- 📧 **Email:** [aliiikarimi@ut.ac.ir](mailto:aliiikarimi@ut.ac.ir), [alikarimi120@gmail.com](mailto:alikarimi120@gmail.com)
- 🐙 **GitHub:** [@alikarimi120](https://github.com/alikarimi120)
- 💼 **LinkedIn:** [alikarimi120](https://www.linkedin.com/in/alikarimi120/)

**Mehdi Alizadeh**

Department of Clinical Biochemistry, School of Medicine, Shahid Beheshti University of Medical Sciences, Tehran, Iran

- 📧 **Email:** [mehdialz99@gmail.com](mailto:mehdialz99@gmail.com)

---

## 📚 Citation

If you use the OpenUrine dataset in your research, please cite:
```bibtex
@article{alizadeh2025multi,
  title={A multi-head YOLOv12 with self-supervised pretraining for urinary sediment particle detection},
  author={Alizadeh, Mehdi and Karimi, Ali and Barikbin, Mohammad Javad and Movahed, Ali and Akbarzadeh, Samad and Sirati-Sabet, Majid and Akhaee, Mohammad Ali},
  journal={Scientific Reports},
  volume={15},
  number={1},
  pages={41347},
  year={2025},
  publisher={Nature Publishing Group UK, London}
}
```

## 📄 License

Academic use is permitted. For commercial use, please contact us for permission.
