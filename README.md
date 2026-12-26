# Vertex AI AutoML Forecasting

A copy of Google's tutorial notebook on forecasting with AutoML in Vertex AI, kept for reference. The code is Google's, not original work.

**Source:** [sdk_automl_tabular_forecasting_batch.ipynb](https://github.com/GoogleCloudPlatform/vertex-ai-samples/blob/main/notebooks/official/automl/sdk_automl_tabular_forecasting_batch.ipynb), from Google's Vertex AI samples

## What the notebook covers

1. Create a time series dataset from public Iowa liquor sales data in BigQuery.
2. Train an AutoML forecasting model with a 30-day horizon.
3. Review the evaluation metrics.
4. Run a batch prediction and view the forecasts.
5. Delete the cloud resources.

## Running it

You need a Google Cloud project, and the services used are billable. Set `PROJECT_ID`, `REGION` and `BUCKET_URI` in the notebook first.

## License

Copyright 2022 Google LLC, under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
