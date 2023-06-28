This page contains relevant info for entity extraction model training and development.

## Data Labelling

Instructions on how to setup LabelStudio using Huggingface spaces can be found here: [LabelStudio README](https://github.com/NeotomaDB/MetaExtractor/blob/main/src/entity_extraction/LabelStudio_README.md)

To begin labelling data the recommended process is:
1. Run the labelling preprocessing script to split articles into bite sized chunks
2. Generate pre-labelled entities for the new text chunks to speed up data labelling
3. Upload the pre-labelled JSON files to the cloud storage bucket attached to the LabelStudio instance

For detailed instructions on how to perform the data labelling see the latter part of the [LabelStudio README](https://github.com/NeotomaDB/MetaExtractor/blob/main/src/entity_extraction/LabelStudio_README.md).

## Model Training

To train the named entity recognition (NER) model follow these steps:

1. Download the latest labelled files from LabelStudio by following the "Downloading Labelled Files Steps" in the [LabelStudio README](https://github.com/NeotomaDB/MetaExtractor/blob/main/src/entity_extraction/LabelStudio_README.md)
2. To train the HuggingFace model follow the steps outlined in the [Hugging Face Training README](https://github.com/NeotomaDB/MetaExtractor/blob/main/src/entity_extraction/training/huggingface/README.md)
3. To train the spaCy model follow the steps outlined in the [spaCy Training README](https://github.com/NeotomaDB/MetaExtractor/blob/dev/src/entity_extraction/training/spacy/README.md)

## Model Retraining

After articles with extracted entities have been reviewed follow the following steps to retrain the NER models and follow on steps:

1. Add all the JSON files (from LabelStudio) and the reviewed article parquet files to a single folder under `data/entity-extraction/raw/`, e.g. `data/entity-extraction/raw/2023-06-28_ner-model-retrain/`
3. Follow the training process outlined above to trigger training of the model which will pull in the new data from the parquet files
4. Upload the retrained model from the model output folders (or Google Drive if training on Colab) to the HuggingFace hub by uploading the new model files following the [HuggingFace upload instructions](https://huggingface.co/docs/hub/models-uploading) or the [Spacy upload instructions](https://huggingface.co/docs/hub/spacy), depending on the model trained.
5. Rebuild the `metaextractor-entity-extraction-pipeline` docker image to pull in the latest models following the instructions here: [Entity Extraction Pipeline Docker Instructions](https://github.com/NeotomaDB/MetaExtractor/blob/main/docker/entity-extraction-pipeline/README.md)
6. Notify the xDD team to pull the latest Docker image from Docker Hub for future entity extraction runs on their servers