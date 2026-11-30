# Walkthrough with example data 
**Dependencies of each method:** iNMF in `inmf/requirements_R.txt`. The Python pins used for SA-GPU and scVI in the
paper (torch 1.13.1 and 2.0.1, which have known security vulnerabilities) were removed from this repository and are kept
in the lab repository: [sa_gpu/requirements_py.txt](https://github.com/geeleherlab/CSI-GEP/blob/ed84b2110bcec900aa06f93b12e5af4b0b8c6249/benchmarking/sa_gpu/requirements_py.txt),
[scvi/requirements_py.txt](https://github.com/geeleherlab/CSI-GEP/blob/ed84b2110bcec900aa06f93b12e5af4b0b8c6249/benchmarking/scvi/requirements_py.txt).
## Prepare count data with only highly variable genes (make sure the count matrix is a sparse matrix)
   ```
   python benchmarking/subset_hvg.py --counts "simulated_data/counts.npz" --num_highvar_genes 2000
   ```
   Resulting file can be found on [Open Science Framework](https://osf.io/tknm2/).
   
## Run CSI-GEP from start to finish
   ```
   bsub < CSI-GEP/csigep_submit.bsub # rescue step is disabled for the complexity of the dataset
   ```
   CSI-GEP automatically determines 41 GEPs at JL = 20 & k = 47.\
   Final results can be found at CSI-GEP/output_for_benchmarking/GEP_results/.

## Run SA-GPU
   ```
   python benchmarking/sa_gpu/cmd_SA_GPU.py
   ```
   SA-GPU automatically picks k = 50. logfile can be found at benchmarking/sa_gpu/output/.\
   Output files can be found on [Open Science Framework](https://osf.io/tknm2/). 

## Run ScVI
   ```
   python benchmarking/scvi/cmd_scvi.py # comment out lines 17 & 18, uncomment line 12
   ```
   Based on the output log file, marginal ll = -185.0074 at k = 42 is relatively the lowest among reasonably large value of k
   ```
   python benchmarking/scvi/cmd_scvi.py # uncomment lines 17 & 18, comment out line 12
   ```
   Output files can be found on [Open Science Framework](https://osf.io/tknm2/) and benchmarking/scvi/output/.

## Run iNMF
   ```
   bsub < benchmarking/inmf/suggestK.bsub
   Rscript becnmarking/inmf/elbow.R # k = 52
   ```
   Modify k value in benchmarking/inmf/inmf_run.R
   ```
   bsub < benchmarking/inmf/inmf.bsub
   ```
   Output files can be found on [Open Science Framework](https://osf.io/tknm2/) and benchmarking/inmf/output/. 
   
## Summary
   1. ### Heatmaps 
      The cell usage scores are converted into contingency table by
      1. first assigning a GEP ID to each cell for which it has the highest usage score; and
      2. selecting cells only expressing a GEP with usage score higher than the avergae of all cells assigned to this GEP.
      Details can be found in the Methods section of our paper. \
      The contingency tables are reordered so that the maximum cell counts lie on the diagonal. \
      ![heatmap](https://github.com/geeleherlab/CSI-GEP/blob/main/benchmarking/summary/heatmaps.png)

   3. ### Customized metrics
      We quantitatively evaluate performace of the methods' capacity to accurately identify ground truth GEPs. Details can be found in the Methods section of our paper. 
   5. ### Simplified silhouette score
      Simplified silhouette score calculated on randomly sampled 5,000 cells using adjusted cosine distance. Details can be found in the Methods section of our paper. 
   7. ### Mutual information
      Mutual information implemented based on contingency tables. Details can be found in the Methods section of our paper. 
   9. ### Adjusted Rand index
      Adjusted Rand index implemented based on contingency tables. Details can be found in the Methods section of our paper. 
      ![comparison](https://github.com/geeleherlab/CSI-GEP/blob/main/benchmarking/summary/metrics.png)
