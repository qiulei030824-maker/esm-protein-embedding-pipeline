# ESM Protein Embedding Pipeline

## 🎯 One-sentence Description
**Simplified multi-species protein embedding pipeline: species.yaml → split → embedding → merge → umap**

## 🧬 Core Philosophy
- **No DAG, no Snakemake, no parser issues**
- **Pure Python + parallel execution**
- **Simple configuration with species.yaml**
- **Automatic chunking for large datasets**

## ⚡ 5-Minute Quick Start

### 1. Setup Environment
```bash
cd esm-protein-embedding-pipeline

# Create conda environment
conda env create -f environment.yaml

# Activate environment
conda activate esm-pipeline
```

### 2. Configure Species
Edit `config/species.yaml`:
```yaml
species:
  rice:
    fasta: /path/to/rice.fa
    description: "Oryza sativa genome"
  
  grape:
    fasta: /path/to/grape.fa
    description: "Vitis vinifera genome"
```

### 3. Run Pipeline
```bash
python run_pipeline.py
```

## 📁 Project Structure
```
esm-protein-embedding-pipeline/
├── README.md                    # This file
├── run_pipeline.py              # Main control script
├── environment.yaml             # Conda environment
├── config/
│   └── species.yaml            # Species configuration
├── scripts/
│   ├── split_fasta.py          # Split FASTA into chunks
│   ├── embed_esm.py            # Generate ESM embeddings
│   ├── merge_embeddings.py     # Merge chunk embeddings
│   └── umap.py                 # UMAP dimensionality reduction
└── logs/                       # Pipeline logs
```

## 🔧 Pipeline Steps

### Step 1: Split
- Splits large FASTA files into manageable chunks (default: 500 sequences per chunk)
- Enables parallel processing
- Creates directory structure: `{output_dir}/{species}/chunks/`

### Step 2: Embed (Parallel)
- Generates ESM embeddings for each chunk
- Uses ESM2 model (default: esm2_t36_3B_UR50D)
- Supports GPU acceleration
- Parallel execution with GNU Parallel

### Step 3: Merge
- Combines embeddings from all chunks
- Preserves sequence IDs and species information
- Creates merged.npy file per species

### Step 4: UMAP
- Performs dimensionality reduction
- Creates 2D visualizations
- Generates PNG plots and CSV files

## ⚙️ Configuration

### species.yaml
```yaml
species:
  species_name:
    fasta: /path/to/fasta.fa      # Required
    description: "Description"     # Optional

settings:
  chunk_size: 500                  # Sequences per chunk
  embedding_model: "esm2_t36_3B_UR50D"  # ESM model
  batch_size: 8                    # Batch size for embedding
  umap_n_neighbors: 15             # UMAP parameter
  umap_min_dist: 0.1               # UMAP parameter
  output_dir: "/path/to/output"    # Base output directory
```

## 🚀 Advanced Usage

### Parallel Execution
The pipeline automatically uses GNU Parallel if available:
```bash
# Install parallel (if not available)
sudo apt install parallel

# Run with custom parallel jobs
parallel -j 16 < embed_jobs.txt
```

### Custom ESM Models
Available ESM models:
- `esm2_t12_35M_UR50D` (12 layers, 35M params)
- `esm2_t30_150M_UR50D` (30 layers, 150M params)
- `esm2_t33_650M_UR50D` (33 layers, 650M params)
- `esm2_t36_3B_UR50D` (36 layers, 3B params) - **Default**

### GPU Acceleration
The pipeline automatically detects and uses GPU if available:
```bash
# Check GPU availability
python -c "import torch; print(torch.cuda.is_available())"

# Force CPU (if needed)
CUDA_VISIBLE_DEVICES="" python run_pipeline.py
```

## 📊 Output Files

### Per Species
```
{output_dir}/{species}/
├── chunks/
│   ├── chunk_0000.fa
│   ├── chunk_0000.npz
│   └── ...
└── merged.npy
```

### UMAP Results
```
{output_dir}/umap_results/
├── umap_results.npz
├── umap_results.csv
├── umap_visualization.png
└── umap_small.png
```

## 🧪 Testing

### Dry Run
```bash
# Test configuration
python run_pipeline.py

# When prompted "Start pipeline? (y/n)", enter "n"
```

### Test with Small Dataset
```bash
# Create test configuration
echo "species:
  test:
    fasta: /path/to/small.fa
    description: \"Test dataset\"

settings:
  chunk_size: 100
  output_dir: \"./test_output\"" > config/test_species.yaml

# Run with test config
python run_pipeline.py
```

## 🔍 Monitoring

### Check Progress
```bash
# View embedding jobs
cat {output_dir}/embed_jobs.txt | wc -l

# Check job logs
tail -f {output_dir}/embed_jobs.log

# Monitor disk usage
du -sh {output_dir}
```

### Debugging
```bash
# Run individual steps
python scripts/split_fasta.py input.fa output_dir 500
python scripts/embed_esm.py --input chunk.fa --output chunk.npz
python scripts/merge_embeddings.py input_dir output.npz
python scripts/umap.py
```

## 🐛 Troubleshooting

### Common Issues

#### Issue: "FASTA file not found"
**Solution**: Check paths in `config/species.yaml`
```bash
ls -la /path/to/your/fasta.fa
```

#### Issue: "ESM model not found"
**Solution**: Install fair-esm
```bash
pip install fair-esm
```

#### Issue: "Out of memory"
**Solution**: Reduce batch size or chunk size
```yaml
settings:
  chunk_size: 250      # Reduce from 500
  batch_size: 4        # Reduce from 8
```

#### Issue: "Parallel not found"
**Solution**: Install GNU Parallel or use sequential mode
```bash
# Install parallel
sudo apt install parallel

# Or edit run_pipeline.py to use sequential mode
# Change: run_embed(config, parallel=False)
```

## 📈 Performance Tips

### For Large Datasets
```yaml
settings:
  chunk_size: 1000      # Larger chunks for fewer files
  batch_size: 16        # Larger batches if GPU memory allows
```

### For Multiple GPUs
```bash
# Set CUDA device
CUDA_VISIBLE_DEVICES="0,1" python run_pipeline.py
```

### Disk Space Management
```bash
# Clean up intermediate files after successful run
rm -rf {output_dir}/*/chunks/*.fa
```

## 🔄 Workflow Integration

### With Snakemake
```python
# Add to existing Snakemake pipeline
rule esm_embeddings:
    input:
        fasta="data/{species}.fa"
    output:
        embeddings="results/{species}/embeddings.npy"
    shell:
        """
        cd esm-protein-embedding-pipeline
        python run_pipeline.py --species {wildcards.species}
        """
```

### With Nextflow
```groovy
process ESMEmbedding {
    input:
    path fasta
    
    output:
    path "embeddings.npy"
    
    script:
    """
    cd esm-protein-embedding-pipeline
    python run_pipeline.py --input $fasta
    """
}
```

## 📚 References

### ESM Models
- [ESM GitHub](https://github.com/facebookresearch/esm)
- [ESM Paper](https://www.biorxiv.org/content/10.1101/2021.07.09.450648v1)

### UMAP
- [UMAP Documentation](https://umap-learn.readthedocs.io/)
- [UMAP Paper](https://arxiv.org/abs/1802.03426)

### Protein Embeddings
- [Protein Language Models Review](https://www.nature.com/articles/s41592-022-01610-3)
- [Embedding Applications](https://www.sciencedirect.com/science/article/pii/S2001037022002665)

## 🤝 Contributing

### Adding New Features
1. Fork the repository
2. Create feature branch
3. Add tests for new functionality
4. Submit pull request

### Reporting Issues
1. Check existing issues
2. Provide error messages and logs
3. Include configuration details
4. Describe expected vs actual behavior

## 📞 Support

### Getting Help
1. Check troubleshooting section above
2. Review script documentation
3. Examine log files in `logs/` directory
4. Test with small dataset first

### Community
- [GitHub Issues](https://github.com/qiulei030824-maker/esm-protein-embedding-pipeline/issues)
- [Bioinformatics Stack Exchange](https://bioinformatics.stackexchange.com/)
- [Biostars](https://www.biostars.org/)

## 🎉 Start Analyzing!
```bash
git clone https://github.com/qiulei030824-maker/esm-protein-embedding-pipeline.git
cd esm-protein-embedding-pipeline
conda env create -f environment.yaml
conda activate esm-pipeline
python run_pipeline.py
```

**Transform your protein sequences into powerful embeddings with one command!**