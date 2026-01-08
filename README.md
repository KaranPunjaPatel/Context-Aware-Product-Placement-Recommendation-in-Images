
<h1>Context-Aware Product Placement Recommendation in Images</h1>

<p>
This repository contains the <strong>implementation</strong> of a context-aware system for recommending
realistic product placement locations in indoor images.
Given a single RGB image and a target product category, the system predicts
<strong>semantically and geometrically plausible placement regions</strong>
using scene understanding, depth reasoning, and learned object co-occurrence priors.
</p>

<p>
This code accompanies the paper:
</p>

<p>
<strong>Context-Aware Product Placement Recommendation in Images</strong><br>
Karan Kavatra, IIT Kharagpur
</p>

<hr>

<h2>Overview</h2>

<p>
Manually deciding where to place a product in an image (for example, a lamp, plant, or chair)
requires understanding scene layout, support surfaces, and object relationships.
This project automates that process by:
</p>

<ul>
    <li>Learning object–object spatial relationships (<code>in</code>, <code>on</code>, <code>near</code>) from ADE20K</li>
    <li>Parsing scenes using semantic segmentation</li>
    <li>Inferring scene geometry using monocular depth estimation</li>
    <li>Generating heatmaps that highlight realistic placement regions</li>
</ul>

<p>
The final output is an intuitive plausibility map indicating the most suitable
locations for inserting a new product.
</p>

<hr>

<h2>Method Pipeline</h2>

<h3>1. Offline Relationship Modeling</h3>
<ul>
    <li>Extracts object co-occurrence statistics from ADE20K</li>
    <li>Models three relationships:
        <ul>
            <li><strong>In</strong> (e.g., painting in wall)</li>
            <li><strong>On</strong> (e.g., lamp on table)</li>
            <li><strong>Near</strong> (contextual proximity)</li>
        </ul>
    </li>
    <li>Produces a statistical relationship database (<code>object_relationships.csv</code>)</li>
</ul>

<h3>2. Live Inference (Placement Recommendation)</h3>
<ul>
    <li>Semantic segmentation using OneFormer (ADE20K)</li>
    <li>Depth estimation using MiDaS</li>
    <li>Target object filtering via learned co-occurrence priors</li>
    <li>Depth-aware heatmap generation for each relationship</li>
    <li>Weighted aggregation into a final placement heatmap</li>
</ul>

<hr>

<h2>Qualitative Results</h2>

<h3>Example 1: Window Placement</h3>

<p>
The system correctly highlights window sills and desks as plausible placement zones
by combining containment, support-surface reasoning, and proximity cues.
</p>

<div class="image-container">
    <img src="./images/fig1.png" alt="Window placement result">
    <div class="image-caption">Figure 1: Context-aware placement heatmap for a window scene.</div>
</div>

<h3>Example 2: Chair Placement</h3>

<p>
For objects such as chairs, the system identifies the floor as the correct support surface
while prioritizing areas near existing chairs and counters.
</p>

<div class="image-container">
    <img src="./images/fig2.png" alt="Chair placement result">
    <div class="image-caption">Figure 2: Context-aware placement heatmap for chair placement.</div>
</div>

<hr>

<h2>Quantitative Evaluation</h2>

<p>
A user study with 15 participants compared:
</p>

<ul>
    <li><strong>Baseline:</strong> Random valid support surface</li>
    <li><strong>Proposed Method:</strong> Highest-scoring heatmap location</li>
</ul>

<p>
<strong>Result:</strong> The proposed method was preferred in <strong>82%</strong> of trials,
indicating significantly higher perceived realism.
</p>

<hr>

<h2>Repository Structure</h2>

<pre>
.
├── data/
│   ├── object_relationships.csv
│   └── mapFromADE.txt
│
├── images/
│   ├── fig1.png
│   ├── fig2.png
│   └── fig3.png
│
├── notebooks/
│   ├── inference_file.ipynb
│   └── preprocess.ipynb
│ 
├── requirements.txt
└── README.html
</pre>

<hr>

<h2>Dependencies</h2>

<ul>
    <li>Python 3.8+</li>
    <li>PyTorch</li>
    <li>OpenCV</li>
    <li>NumPy</li>
    <li>Pandas</li>
    <li>Shapely</li>
    <li>HuggingFace Transformers</li>
    <li>OneFormer (ADE20K)</li>
    <li>MiDaS (DPT)</li>
</ul>

<p>Install dependencies:</p>

<pre>
pip install -r requirements.txt
</pre>

<hr>

<h2>Running the System</h2>

<h3>1. Generate relationship database</h3>
<pre>
python src/relationship_mining/build_relationship_db.py
</pre>

<h3>2. Run placement recommendation</h3>
<pre>
python src/realistic_locator/run_locator.py --image path/to/image.jpg --product lamp
</pre>

<h3>3. Output</h3>
<ul>
    <li>Final placement heatmap overlaid on the input image</li>
    <li>Optional individual <code>in</code>, <code>on</code>, and <code>near</code> heatmaps</li>
</ul>

<hr>

<h2>Limitations</h2>

<ul>
    <li>Relies on monocular (relative) depth estimation</li>
    <li>Produces 2D placement recommendations only</li>
    <li>Performance depends on segmentation accuracy</li>
    <li>Does not reason about object size, physics, or 3D pose</li>
</ul>

<hr>

<h2>Future Work</h2>

<ul>
    <li>Extend 2D heatmaps to 3D pose estimation (6-DoF)</li>
    <li>Integrate lightweight physics for stability validation</li>
    <li>Use heatmaps as spatial priors for GAN-based image compositing</li>
    <li>Enable full photorealistic object insertion</li>
</ul>

<hr>

<h2>Ethical Considerations</h2>

<p>
Automated object insertion raises concerns regarding deceptive image manipulation,
especially in advertising contexts. This system is intended as a
<strong>decision-support tool</strong>, not a fully autonomous content generator.
</p>

<hr>

<h2>Citation</h2>

<pre>
@article{Kavatra2025ContextAwarePlacement,
  title={Context-Aware Product Placement Recommendation in Images},
  author={Kavatra, Karan},
  institution={IIT Kharagpur},
  year={2025}
}
</pre>

