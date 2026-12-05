════════════════════════════════════════════════════════════════════════
  CREDIT CARD CUSTOMER SEGMENTATION — README + ASSETS BUNDLE
════════════════════════════════════════════════════════════════════════

WHAT IS IN THIS ZIP
-------------------
  README.md              → the complete GitHub README (drop-in replacement)
  assets/                → every image/GIF/PDF the README references
  README_ASSETS.txt      → this file

HOW TO PUBLISH ON GITHUB (3 steps)
----------------------------------
  1. Upload the whole "assets" folder to the root of your repository.
     GitHub → Add file → Upload files → drag the folder → Commit.

  2. Replace your existing README.md with the README.md from this zip.
     GitHub → open README.md → pencil (Edit) → delete all → paste the
     new content → Commit.   (Or just upload README.md.)

  3. Set your video link. The README contains "YOUR_VIDEO_ID" TWICE
     (the big red ▶️ button and the "Watch the full walkthrough" button).
     Replace both with your real YouTube ID, e.g.
        https://youtu.be/YOUR_VIDEO_ID   →   https://youtu.be/dQw4w9WgXcQ
     Tip: Ctrl+F "YOUR_VIDEO_ID" in the README before committing.

IMPORTANT NOTES
---------------
  • Keep the folder name "assets" exactly as it is — the README paths
    are relative (assets/header.gif, assets/01_pipeline.png, ...).

  • The "Question File" and "Theory PDF" buttons point to the PDFs in
    assets/ (assets/Question_File.pdf and
    assets/Credit_Card_Segmentation_Theory.pdf). They open in GitHub's
    PDF viewer automatically.

  • The "Python File" button points to
    CreditCardSegmentation_UnsupervisedLearning.ipynb in your repo root.
    That file already exists — do not rename it, or update the link.

  • Mermaid diagrams (5 of them) render natively on GitHub. No action needed.

  • Math formulas use GitHub's built-in LaTeX support ($$ ... $$).

  • The GIFs animate on GitHub automatically. If they look static in an
    editor preview, that editor simply does not animate GIFs — GitHub will.

  • File sizes: assets/ is about 6.5 MB in total, which is well within
    GitHub's limits (100 MB per file / 1 GB soft repo limit).

FILE-FOLDER MAP
---------------
  assets/header.gif                      animated title banner
  assets/footer.gif                      animated footer
  assets/kmeans_demo.gif                 K-Means centroid convergence animation
  assets/logo.png                        project logo
  assets/01_pipeline.png                 7-stage pipeline banner
  assets/02_distributions_logx.png       EDA histograms
  assets/03_correlation_heatmap.png      17-feature correlation matrix
  assets/04_pareto_curve.png             80/20 purchase concentration
  assets/05_outlier_capping.png          winsorisation before/after
  assets/06_log_transform.png            log1p before/after
  assets/07_pca_variance.png             PCA cumulative variance
  assets/08_elbow_silhouette.png         elbow + silhouette curves
  assets/09_kmeans_scatter.png           K-Means 2-D cluster views
  assets/10_kmeans_3d.png                K-Means 3-D cluster view
  assets/11_dendrogram.png               Ward dendrogram with cut line
  assets/12_agg_scatter_crosstab.png     Ward clusters + agreement crosstab
  assets/13_dbscan_knn.png               k-NN distance curve for eps
  assets/14_dbscan_heatmap.png           eps × min_samples grid search
  assets/15_dbscan_result.png            DBSCAN clusters + noise points
  assets/16_algorithm_comparison.png     3-metric algorithm comparison
  assets/17_persona_radar.png            radar fingerprints of the 4 personas
  assets/18_segment_sizes.png            segment-size donut chart
  assets/Question_File.pdf               project brief / task sheet
  assets/Credit_Card_Segmentation_Theory.pdf   7-page theory notes with the math

Generated for Jeel Prajapati · Credit-Card-Customer-Segmentation
