Austin data

import pandas as pd
from sodapy import Socrata
# API Keys
from config import (access_token, 
                    access_token_secret,
                    access_user)
# Example authenticated client (needed for non-public datasets):
#client = Socrata("data.austintexas.gov",
#                  access_token,
#                  username=access_user,
#                  password=access_token_secret)
client = Socrata("data.austintexas.gov", None)
# First 2000 results, returned as JSON from API / converted to Python list of
# dictionaries by sodapy.
results_outcomes = client.get("9t4d-g238", limit=2000)
results_intakes = client.get("fdzn-9yqv", limit=2000)
# Convert to pandas DataFrame
df_outcomes = pd.DataFrame.from_records(results_outcomes)
df_outcomes.head(20)
# Convert to pandas DataFrame
df_intakes = pd.DataFrame.from_records(results_intakes)
df_intakes.head(20)


Louisville data

import datadotworld as dw
# Datasets are referenced by their path
dataset_key = 'louisville/animal-service-intake-and-outcome'
# Or simply by their URL
dataset_key = 'https://data.world/louisville/animal-service-intake-and-outcome'
# Load dataset (onto the local file system)
dataset_local = dw.load_dataset(dataset_key)  # cached under ~/.dw/cache
list(dataset_local.dataframes)
results = dw.query("louisville/animal-service-intake-and-outcome","SELECT * FROM animal_service_intake_and_outcome_1 LIMIT 100")
    
df = results.dataframe
df.head(40)

