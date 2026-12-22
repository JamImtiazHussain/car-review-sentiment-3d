# Car Review Sentiment Analysis: BERT vs. DistilBERT (3D)

An interactive 3D web application that compares **BERT** (`textattack/bert-base-uncased-imdb`) and **DistilBERT** (`distilbert/distilbert-base-uncased-finetuned-sst-2-english`) on consumer automotive review sentiment analysis.

## Links
- **Live 3D Demo (GitHub Pages):** *(Paste your GitHub Pages URL here after Step 4)*
- **Hugging Face Space API:** https://huggingface.co/spaces/Jam-Imtiaz/car-review-sentiment-api
- **Evaluation Dataset:** https://huggingface.co/datasets/Gflorent/car-reviews

## Evaluation Results (200 Car Reviews)
| Metric | Model A: BERT | Model B: DistilBERT | Difference |
| :--- | :---: | :---: | :--- |
| **Accuracy** | 87.50% | 80.50% | BERT is +7.0% higher |
| **F1 Score** | 0.8634 | 0.7746 | BERT is +0.0888 higher |
| **Avg. Inference Time** | 416.9 ms/review | 242.6 ms/review | DistilBERT is 1.7× faster |
| **Parameters** | 109.5 Million | 67.0 Million | DistilBERT is 38.8% smaller |
| **Model Size** | 417.6 MB | 255.4 MB | DistilBERT uses 38.8% less memory |

## How to Use
1. Open the live demo URL.
2. Enter any automotive review (e.g., *"Comfortable seats, amazing AC cooling, and very low maintenance cost."*).
3. Click **Analyze Review (Live API)** to see real-time sentiment labels (`POSITIVE` / `NEGATIVE`), confidence percentages, inference speed, and animated 3D bars.
4. Drag to rotate and scroll to zoom the 3D scene.

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript, Three.js (`OrbitControls`), `@gradio/client`
- **Backend:** Python, Gradio, Hugging Face Transformers, PyTorch (hosted on Hugging Face Spaces)
- **Evaluation:** Google Colab (200 balanced samples from `Gflorent/car-reviews`)
