# Recycling Waste Classifier

An image classifier that sorts waste into six classes: cardboard, glass, metal, paper, plastic and trash. This is my first AI project.

## Method
- Dataset: TrashNet by Gary Thung and Mindy Yang (2,527 images), downloaded from Kaggle (feyzazkefe/trashnet)
- Model: MobileNetV2 (transfer learning) with data augmentation and dropout
- Split: 80% training, 20% validation
- Tools: Python, TensorFlow, Google Colab, Gradio

## Results
Validation accuracy is about 85%.

Tests with my own photos:

| Item | Actual | Predicted | Confidence |
|---|---|---|---|
| Creamer can | metal | metal | 97.1% |
| Water bottle | plastic | plastic | 98.5% |
| Lined paper | paper | cardboard | 84.8% |

## What I learned
- Freezing the pretrained layers made a big difference. Without it, validation accuracy stayed around 20–40%.
- The model can be confident and still wrong, as with the lined paper.

## Future work
- Add more photos of local waste
- Test all six classes with real items

## How to run
Open the notebook in Google Colab, use a T4 GPU and run the cells one by one.
