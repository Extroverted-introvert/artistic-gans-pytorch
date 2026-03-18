

# Artistic Generative Adversarial Networks (GANs): From Fundamentals to Creative Exploration

This project provides a comprehensive, hands-on introduction to Generative Adversarial Networks (GANs) for artistic image generation. Through a series of four Jupyter notebooks, you will journey from the theoretical foundations of GANs to building, training, evaluating, and creatively exploring your own art-generating models.

Using a curated subset of the WikiArt dataset, this project allows you to witness how a neural network can learn to create novel, stylistically coherent artworks from scratch, starting from nothing but random noise.

![alt text](dataset_images.png)
---

## 🚀 Project Structure

This project is divided into four sequential notebooks, each building upon the last.

#### Notebook 1: An Artistic Beginning
Introduces the core concepts of the Generator vs. Discriminator duel. You will build and train a minimal, shallow GAN to understand the fundamental adversarial training loop and see how structure emerges from noise.

#### Notebook 2: Training Deep Convolutional GANs (DCGANs)
Upgrades the architecture to a **Deep Convolutional GAN (DCGAN)**, a more stable and powerful model. This notebook covers key architectural improvements like `BatchNorm2d`, deeper convolutional stacks, and specific weight initialization that lead to higher-quality images.

#### Notebook 3: Evaluating GANs & Common Challenges
Dives into the complexities of evaluating generative models. You will learn to identify common failure modes like **mode collapse** and assess a GAN's performance based on visual quality, diversity, and stability, rather than simple loss metrics.

#### Notebook 4: Creative Exploration & Applications
Shifts from training to creativity. Using a pretrained model, you will explore the latent space, perform **style blending**, and create smooth artistic transitions through **interpolation**. This notebook also reflects on the creative applications and ethical implications of AI-generated art.

---

## 🧠 Key Concepts Covered
- **Generative Adversarial Networks (GANs):** Theory, architecture, and the minimax game.
- **Deep Convolutional GANs (DCGANs):** Architecture using `ConvTranspose2d`, `BatchNorm2d`, and `LeakyReLU`.
- **Model Training:** Adversarial training loop, Binary Cross-Entropy loss, and the Adam optimizer.
- **GAN Evaluation:** Qualitative assessment of image quality, diversity, and training stability.
- **Common Challenges:** Understanding and identifying mode collapse and vanishing gradients.
- **Latent Space Exploration:** Manipulating the latent vector `z` for creative control.
- **Artistic Applications:** Latent interpolation (morphing), style blending, and other creative uses.
- **Ethical Considerations:** Discussion on deepfakes, copyright, and dataset bias in generative AI.

---

## 🖼️ Dataset

This project uses a curated, downsampled subset of the **WikiArt dataset**. The subset contains approximately 8,000–10,000 images, resized to 64x64 pixels, and balanced across six distinct artistic styles:
- Abstract Expressionism
- Baroque
- Cubism
- Impressionism
- Realism
- Symbolism

This smaller dataset enables efficient training and experimentation, even on a CPU, while retaining stylistic diversity.

---

## ⚙️ Getting Started

### Prerequisites
- Python 3.8+
- PyTorch
- Torchvision
- Matplotlib
- NumPy

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/artistic-gans.git
    cd artistic-gans
    ```

2.  **Set up your environment:** It is recommended to use a virtual environment.
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
    *(Note: A `requirements.txt` file should be created containing `torch`, `torchvision`, `matplotlib`, and `numpy`)*

4.  **Download the Dataset:** Ensure the `WikiartSubsetDataset/` folder is present in the project's root directory.

5.  **Run the Notebooks:** Launch Jupyter Lab or Jupyter Notebook and run the notebooks in order, from `1_Minimal_GAN.ipynb` to `4_Creative_Exploration.ipynb`.
    ```bash
    jupyter lab
    ```

---

## 🎨 Results Showcase

#### Training Progression
Observe how the generator's output evolves from random noise to structured, art-like textures over epochs.

![alt text](epoch30output.png)

#### Latent Space Interpolation
A smooth visual transition between two distinct artistic styles, demonstrating a well-structured and continuous latent space learned by the model.


![alt text](latent_interpolation.png)

---

## ⚖️ Creative & Ethical Reflections

This project concludes with a reflection on the broader impact of generative models. We discuss how GANs can be used as collaborative tools in art and design, while also considering the critical ethical challenges they present, including:
- **Misinformation and Deepfakes:** The dual-use nature of generative technology.
- **Copyright and Authorship:** The unresolved legal questions of AI-generated content.
- **Dataset Bias:** The risk of amplifying cultural and stylistic biases present in the training data.

The goal is to foster a responsible and thoughtful approach to building and deploying creative AI.