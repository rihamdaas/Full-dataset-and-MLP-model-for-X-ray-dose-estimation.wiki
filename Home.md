<h1>AI-Based X-ray Dose Estimation Using Physics Features (Full Dataset)</h1>
<h2>Description</h2>
<p>This project aims to estimate patient radiation dose directly from X-ray images using AI and physics-based image features.<br>
It provides a robust experiment using a Multi-Layer Perceptron (MLP) trained on features like noise variance, sharpness, entropy, mean intensity, and standard deviation of intensity.</p>
<h2>Key Highlights</h2>
<ul>
<li>
<p>First-of-its-kind approach combining AI with physics-based image features for dose estimation.</p>
</li>
<li>
<p>Trained on <strong>full dataset of 5,606 X-ray images</strong>.</p>
</li>
<li>
<p>Excellent predictive performance:</p>
<ul>
<li>
<p>R² = 0.928</p>
</li>
<li>
<p>MAE = 0.0357</p>
</li>
<li>
<p>RMSE = 0.0439</p>
</li>
</ul>
</li>
<li>
<p>License: <strong>Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)</strong></p>
</li>
</ul>
<h2>Dataset</h2>
<h3>Current Dataset</h3>
<ul>
<li>
<p><strong>5,606 chest X-ray images</strong> sampled from the NIH ChestX-ray14 dataset.</p>
</li>
<li>
<p><strong>CSV file</strong>: <code inline="">nihr_features_full.csv</code> containing physics-based features for each image:</p>
<ul>
<li>
<p>Noise variance (<code inline="">noise_var</code>)</p>
</li>
<li>
<p>Sharpness (<code inline="">sharpness</code>)</p>
</li>
<li>
<p>Entropy (<code inline="">entropy</code>)</p>
</li>
<li>
<p>Mean intensity (<code inline="">mean_intensity</code>)</p>
</li>
<li>
<p>Standard deviation of intensity (<code inline="">std_intensity</code>)</p>
</li>
<li>
<p>Dose simulation parameters (<code inline="">scale</code>, <code inline="">noise_std</code>)</p>
</li>
</ul>
</li>
<li>
<p>Images included for model training and evaluation.</p>
</li>
</ul>
<h3>Impact &amp; Use Cases</h3>
<ul>
<li>
<p>Controlled environment to study how X-ray image features change under different dose levels.</p>
</li>
<li>
<p>Supports AI research in:</p>
<ul>
<li>
<p>Dose estimation models</p>
</li>
<li>
<p>Image quality assessment</p>
</li>
<li>
<p>Low-dose image denoising/enhancement</p>
</li>
<li>
<p>Medical physics education</p>
</li>
<li>
<p>Deep learning preprocessing for regression tasks</p>
</li>
</ul>
</li>
</ul>
<h2>Methods</h2>
<h3>Feature Extraction</h3>
<p>Physics-based image features extracted:</p>
<ul>
<li>
<p>Noise variance</p>
</li>
<li>
<p>Sharpness (Laplacian)</p>
</li>
<li>
<p>Entropy</p>
</li>
<li>
<p>Mean intensity</p>
</li>
<li>
<p>Standard deviation of intensity</p>
</li>
</ul>
<h3>Model Architecture</h3>
<ul>
<li>
<p><strong>Baseline Model:</strong> Multi-Layer Perceptron (MLP)</p>
</li>
<li>
<p>Input: extracted features</p>
</li>
<li>
<p>Output: predicted dose scale</p>
</li>
</ul>
<h3>Training Details</h3>
<ul>
<li>
<p>Train/Test split: 80% / 20%</p>
</li>
<li>
<p>Optimizer: Adam</p>
</li>
<li>
<p>Loss: Mean Squared Error (MSE)</p>
</li>
</ul>
<h3>Visualization</h3>
<ul>
<li>
<p>Scatter plot of <strong>Noise variance vs Dose scale</strong></p>
</li>
<li>
<p>Feature correlation heatmaps</p>
</li>
<li>
<p>True vs Predicted dose scatter plots</p>
</li>
</ul>
<h2>Results</h2>
<h3>Performance Metrics</h3>
<ul>
<li>
<p>Test MSE: 0.0019266</p>
</li>
<li>
<p>R² Score: 0.928</p>
</li>
<li>
<p>MAE: 0.0357</p>
</li>
<li>
<p>RMSE: 0.0439</p>
</li>
</ul>
<h3>Example Features (first 5 rows)</h3>

noise_var | sharpness | entropy | mean_intensity | std_intensity | image | scale | noise_std
-- | -- | -- | -- | -- | -- | -- | --
128.946312 | 5.954725 | 7.071649 | 0.543982 | 0.152216 | 00006199_010.png | 1.0 | 0.005
579.177549 | 18.704257 | 6.823825 | 0.435256 | 0.123151 | 00006199_010.png | 0.8 | 0.020
2087.355663 | 36.349570 | 6.593358 | 0.326636 | 0.098867 | 00006199_010.png | 0.6 | 0.040
61.793052 | 5.742437 | 7.469461 | 0.667077 | 0.213602 | 00003503_000.png | 1.0 | 0.005
539.571305 | 18.472152 | 7.253194 | 0.533670 | 0.171944 | 00003503_000.png | 0.8 | 0.020


<h2>Future Work / Roadmap</h2>
<ul>
<li>
<p>Explore <strong>CNN models</strong> for direct image input</p>
</li>
<li>
<p>Publish <strong>research paper</strong> on AI-based dose estimation in medical imaging journals</p>
</li>
<li>
<p>Investigate <strong>real-time clinical deployment</strong> potential</p>
</li>
</ul>
<h2>References</h2>
<ul>
<li>
<p>NIH ChestX-ray14 Dataset: [Link]<https://www.kaggle.com/datasets/nih-chest-xrays/sample>
</li>
<li>
<p>Physics-based feature extraction methods: Noise, Sharpness, Entropy</p>
</li>
<li>
<p>Kaggle datasets and simulated low-dose X-ray studies</p>
</li>
</ul>
<hr>

