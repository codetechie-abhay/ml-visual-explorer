import pypandoc

content = """# ML & CNN Visual Explorer

An interactive learning platform that makes Machine Learning and Deep Learning concepts easier to understand through visual demonstrations and concise notes.

🌐 **Live Demo:** https://codetechie-abhay.github.io/ml-visual-explorer/

## Features

- **Linear Regression & Gradient Descent** – Explore predictions, loss, and parameter updates.
- **CNN Filters** – Visualize edge detection, color filters, and feature maps.
- **Blurring & Pooling** – Understand convolution, stride, and dimensionality reduction.
- **CNN Notes** – Learn core concepts and popular CNN architectures.
- **Gaussian Distribution** – Explore mean, standard deviation, and practical applications.
- **VAE & GAN** – Understand latent spaces and generative models through interactive visuals.

## Purpose

Built to make complex ML and CNN concepts intuitive through hands-on experimentation and visualization.

## Author

**Abhay Nautiyal**  
Research Associate @ BEL CRL

---

⭐ Explore the project: https://codetechie-abhay.github.io/ml-visual-explorer/
"""

output_path = "/mnt/data/README.md"
pypandoc.convert_text(content, "md", format="md", outputfile=output_path, extra_args=["--standalone"])
print(f"Created: {output_path}")
