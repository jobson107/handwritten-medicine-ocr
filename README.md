# Handwritten Medicine Name Recognition using TrOCR

## Project Overview

This project focuses on recognizing handwritten medicine names from images using **Transformer-based Optical Character Recognition (TrOCR)**.

The objective is to develop an OCR pipeline that can recognize handwritten medicine names, evaluate prediction performance, and introduce a safety-aware prediction mechanism to reduce potentially dangerous medicine-name substitutions.

The project uses Microsoft's pretrained TrOCR handwritten model and fine-tunes it on a medicine handwriting dataset.

## Model Used

**Microsoft TrOCR Base Handwritten**

- Pretrained model: `microsoft/trocr-base-handwritten`
- Architecture: Vision Encoder-Decoder Transformer
- Framework: PyTorch and Hugging Face Transformers

Two approaches are evaluated:

1. **Baseline TrOCR:** Predictions generated directly using the pretrained model.
2. **Fine-tuned TrOCR:** The pretrained model is further trained using the medicine handwriting training dataset.

## Project Workflow

### 1. Dataset Preparation

- Load training and testing labels.
- Match image filenames with their corresponding medicine-name labels.
- Verify image availability.
- Convert images to RGB format.
- Process images using the TrOCR processor.

### 2. Baseline Model Evaluation

The pretrained TrOCR model is evaluated on the test dataset without additional training.

Performance is measured using:

- Character Error Rate (CER)
- Word Error Rate (WER)
- Exact Match Accuracy

### 3. Fine-Tuning

The pretrained TrOCR model is fine-tuned using the medicine handwriting dataset.

Training configuration:

| Parameter | Value |
|---|---|
| Model | TrOCR Base Handwritten |
| Epochs | 3 |
| Batch size | 4 |
| Learning rate | 5e-5 |
| Gradient accumulation | 2 |
| Validation split | 10% |
| Random state | 42 |

The training and validation losses are monitored across epochs.

### 4. Model Comparison

The baseline and fine-tuned models are compared using:

- Character Error Rate
- Word Error Rate
- Exact Match Accuracy

Visual comparison and prediction results are saved for analysis.

### 5. Medicine Safety Evaluation

Since medicine-name recognition is a safety-sensitive task, incorrect predictions require additional consideration.

A medicine lexicon is constructed from the training labels.

Predictions are categorized into:

- **Correct:** Predicted medicine name matches the actual medicine name.
- **Potential Dangerous Substitution:** Incorrect prediction matches another medicine in the known vocabulary.
- **Unrecognized / Outside Vocabulary:** Prediction does not match a known medicine name.

### 6. Confidence-Based Abstention

A confidence-based decision mechanism is introduced.

- Predictions with confidence below 0.70 are marked as `ABSTAIN`.
- Predictions meeting the threshold are accepted.
- Accepted predictions and abstentions are evaluated separately.

The objective is to examine the trade-off between prediction coverage and accuracy.

## Evaluation Metrics

**Character Error Rate (CER)**

Measures character-level differences between actual and predicted medicine names.

**Word Error Rate (WER)**

Measures word-level recognition errors.

**Exact Match Accuracy**

Measures the percentage of predictions that exactly match the reference medicine names, ignoring case and surrounding whitespace.

**Coverage**

Measures the percentage of test images for which the system provides an accepted prediction rather than abstaining.

**Accuracy on Accepted Predictions**

Measures recognition accuracy among predictions that pass the confidence threshold.

## Repository Structure

```text
handwritten-medicine-ocr/
│
├── trocr_base_handwritten (1).ipynb
│
├── trocr_base_results.csv
├── fine_tuned_trocr_results.csv
├── trocr_model_comparison.csv
├── full_model_comparison.csv
├── medicine_safety_results.csv
├── final_safety_predictions.csv
│
├── model_comparison.png
└── training_loss.png
```

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- TrOCR
- Pandas
- NumPy
- Pillow (PIL)
- Matplotlib
- Scikit-learn
- JiWER
- Google Colab

## How to Reproduce the Results

### Requirements

A GPU-enabled Google Colab environment is recommended.

### Step 1: Open the Notebook

Open `trocr_base_handwritten (1).ipynb` in Google Colab.

### Step 2: Install Dependencies

Run:

```python
!pip install -U "transformers<5.0.0" torch torchvision
!pip install jiwer tqdm pandas matplotlib scikit-learn pillow
```

### Step 3: Prepare the Dataset

Upload the dataset ZIP file to Google Colab.

The notebook expects the following structure after extraction:

```text
medicine_dataset/
└── Dataset/
    ├── Train_Set/
    ├── Test_Set_500/
    ├── Train_Label.csv
    └── Test_Label_500.csv
```

### Step 4: Execute the Notebook

Run the notebook cells sequentially to:

1. Load the pretrained TrOCR model.
2. Evaluate baseline predictions.
3. Fine-tune the model.
4. Evaluate fine-tuned predictions.
5. Compare both models.
6. Perform medicine safety evaluation.
7. Apply confidence-based abstention.
8. Generate prediction and evaluation CSV files.

## Output Files

| File | Description |
|---|---|
| `trocr_base_results.csv` | Baseline predictions |
| `fine_tuned_trocr_results.csv` | Fine-tuned model predictions |
| `trocr_model_comparison.csv` | Baseline and fine-tuned metric comparison |
| `full_model_comparison.csv` | Image-level prediction comparison |
| `medicine_safety_results.csv` | Medicine safety categorization |
| `final_safety_predictions.csv` | Final predictions with confidence and abstention decisions |
| `model_comparison.png` | Model performance comparison graph |
| `training_loss.png` | Training and validation loss graph |

## Limitations

- Handwriting variations and image quality can affect recognition performance.
- Similar medicine names can lead to potentially dangerous substitutions.
- Confidence scores do not guarantee that a prediction is medically correct.
- The confidence threshold requires further validation before real-world deployment.
- The system is an experimental OCR solution and should not independently determine or verify medication identity.

## Conclusion

This project explores handwritten medicine-name recognition using pretrained and fine-tuned TrOCR models.

Beyond conventional OCR evaluation, it introduces a safety-aware prediction approach involving medicine vocabulary checks and confidence-based abstention.

The objective is to investigate how OCR performance and selective prediction can contribute to safer handwritten medicine-name recognition.
