# MartianSpeak: Fine-Tuning Gemma 3 for Game NPC Dialogue

Fine-tunes Google's Gemma 3 270M so it talks like a Martian non-player character (NPC) in a mobile game.

## Tech stack
- Model: `unsloth/gemma-3-270m-it`, loaded with `load_in_4bit=True`
- Method: LoRA (`r=8`, `lora_alpha=8`)
- Libraries: Unsloth, TRL, PEFT, Hugging Face Datasets
- Hardware used: Tesla T4 GPU (Google Colab)

## Dataset
[`bebechien/MobileGameNPC`](https://huggingface.co/datasets/bebechien/MobileGameNPC), `martian` configuration: 25 pairs of player lines and alien replies.

## Workflow
1. Load the model and test it before training.
2. Add LoRA adapters.
3. Format the data with the Gemma 3 chat template.
4. Train with `SFTTrainer`.
5. Test the same prompt again.

## Training settings
| Setting | Value |
| --- | --- |
| Epochs | 30 |
| Batch size | 2 (4 accumulation steps) |
| Learning rate | 2e-4 |
| Total steps | 120 |
| Trainable parameters | 1,898,496 (0.70%) |

## Results
Training loss fell from 8.08 (step 5) to 1.91 (step 120) in about 11 minutes.

**Prompt:** "Hello there."

- **Before:** a generic "I'm a large language model" reply.
- **After:** "Da zorp iz zappy. Iz not very... wet. Terran iz very wet. May more of you have k'tak... wet like my genezy?"

The model picked up the speaking style, but the reply doesn't really answer the greeting.

## How to run
Open `Copy_of_Finetuning_LLMs.ipynb` in Google Colab, select a T4 GPU and run the cells in order.

## Limitations
- Only 25 training examples and no test set.
- Replies vary between runs because of sampling.
- The notebook does not save the trained adapter.
