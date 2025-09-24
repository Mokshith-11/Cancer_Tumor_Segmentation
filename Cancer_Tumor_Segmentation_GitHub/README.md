
# 🧠 Cancer Tumor Segmentation

Final Year B.Tech Project using U-Net / Attention U-Net for brain tumor segmentation.

## 🚀 How to Run in Google Colab

```python
!git clone https://github.com/<your-username>/Cancer_Tumor_Segmentation.git /content/project
%cd /content/project
!pip install -r requirements.txt

!python src/preprocess.py
!python src/train.py --model unet
!python src/inference.py
```
