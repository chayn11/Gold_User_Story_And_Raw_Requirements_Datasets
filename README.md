# Gold_User_Story_And_Raw_Requirements_Datasets
Dataset archive for COMP30040 Dissertation - Can LLMs help users compose User Stories For Their Software Requirements?

**COMP30040 Third Year Project 

**Author** Chayn Hotchandani

This repository archives the dataset used in the dissertation:
> *"Can LLM Models help users compose user stories for their Software Requirements?"*

---

## Repository Contents

| File | Description |
|---|---|
| `requirements_gold_user_stories.csv` | Cleaned dataset - 482 requirement - story pairs |
| ` README.md` | Please see the references for the dataset |
| `LICENSE` | CC BY 4.0 license with full Dalpiaz. F. (2018) atttribution |

---

## How to Download and use the Dataset

### Option 1 - Download the CSV Directly

1. Click on `requirements_gold_user_stories.py` in the file list above
2. Click the **Download raw file** button (arrow icon, top right)
3. Save the file to the same folder as your Python scripts
4. The file is ready to use - no extraction needed

### Option 2 - Clone the full repository

```bash
git clone https://github.com/chayn-hotchandani/Gold_User_Story_And_Raw_Requirements_Dataset.git
```

Then copy the CSV to your working directory:

```bash
cp Gold_User_Story_And_Raw_Requirements_Dataset/requirements_gold_user_stories.csv .
```

### USing the dataset with the experiment code

Once downloaded, the CSV must be in the same folder as `user_story_pipeline.py` . 
The filename in the code is already set to match:

```python
DATASET_PATH = "requirements_gold_user_stories.csv"
```

No further configuration is needed.

---

## Dataset Description

### Original source

**Dalpiaz, Fabiano (2018), “Requirements data sets (user stories)”, Mendeley Data, V1, 
doi: 10.17632/7zbk8zsd8y.1

### Columns

|---|---|
| `raw_requirements` | Structured Software Requirements (input to the LLMs) |
| `gold_user_story` | Human-written Agile User Stories (gold standard for scoring) |

### Important Note On Raw Requirements

The `raw_requirement` column in this cleaned dataset has been reconstructued by the project author based oon the gold-standard user stories originally provided by Dalpiaz (2018), following human expert feedback received during the evaluation phase of this dissertation. The reconstruction followed standard Agile requirements engineering conventions to produce structured third-person system requirement statements that correspond to each gold-standard story.

The `gold_user_story` column is unchanged from the original Dalpiaz (2018) dataset and represents the unmodified human-written user stories used as the evaluation gold standard.

## Files used

Federal Spending (Broker)
Camping Management
NSF Research

### Cleaning rows

Had 496 rows initially which after cleaning became 482.

---

## How is the dataset being used

Each `raw_requirement` was sent to the three LLMs.

Generated user stories were scored against `gold_user_story` using cosine similarity via the `all-Mini-L6-v2` sentence transformer. Further have performed human evaluation on these and the Acceptance Criteria produced when using the INVEST principle.

---

## License

The file `requirements_gold_user_stories.csv` is a cleaned derivative of the Dalpiaz (2018) dataset and is shared under the same license.

See the ` LICENSE` file in this repository for full terms.

**Required attribution when using this dataset:**
> Dalpiaz, Fabiano (2018), “Requirements data sets (user stories)”, Mendeley Data, V1, 
> doi: 10.17632/7zbk8zsd8y.1
> doi:https://doi.org/10.17632/7zbk8zsd8y.1. Licensed under CC BY 4.0.
> Cleaned by Chayn Hotchandani

---


## References

- Dalpiaz, F. (2018). Requirements data sets (user stories). data.mendeley.com, [online] 1. 
doi:https://doi.org/10.17632/7zbk8zsd8y.1. Licensed under CC BY 4.0.