# Theia: AI-Driven Anomaly Detection for IoT Networks

Theia is a proof-of-concept that detects attacks in IoT network traffic by learning what normal traffic looks like and flagging what doesn't fit. We built and compared two deep learning approaches, an **LSTM autoencoder** and a **GAN**, on two public datasets.

Developed by Team C08 (The Mighty Nein) for 41909 Cybersecurity Capstone Studio at the University of Technology Sydney, 2026.

> **Status:** university prototype. It works on recorded datasets, not live traffic, and is not ready for production use.

## How it works

1. **Prepare:** clean the traffic records, map labels to categories (benign, DoS, DDoS, brute-force, botnet) and scale the features.
2. **Train on benign traffic only:** the models never see an attack during training.
3. **Score:** the LSTM uses reconstruction error, and the GAN uses its discriminator's output.
4. **Flag:** anything above the 95th percentile of benign validation scores is treated as an anomaly.

| | LSTM autoencoder | GAN |
|---|---|---|
| Framework | TensorFlow/Keras | PyTorch |
| Input | Sliding windows of 10 consecutive records | Single records reshaped to 16x16 |
| Architecture | LSTM encoder (64, 16) and decoder (16, 64) | DCGAN-style generator and discriminator |

## Results

| Model | Dataset | Attack recall | Attack F1 | False positive rate | ROC-AUC |
|---|---|---|---|---|---|
| LSTM | Aposemat IoT-23 | 100% | 0.97 | 20.7% | 0.81 |
| LSTM | CICIoT2023 | 95% | 0.96 | 90.1% | 0.54 |
| GAN | Aposemat IoT-23 | 66% | 0.79 | 5.1% | 0.85 |
| GAN | CICIoT2023 | 44% | 0.61 | 4.9% | 0.51 |

The first three rows come from the outputs saved in this repository's notebooks. The GAN CICIoT2023 row comes from our project report, because that notebook was saved without outputs. Other runs gave slightly different figures.

**The two IoT-23 rows are not a like-for-like comparison.** The GAN test set includes horizontal port scans, which make up over half of its records. The LSTM notebook excludes them as out of scope. On the categories they share, the GAN detected 98.4% of DDoS and 97.2% of botnet records.

### What we learned

- **High recall and F1 can hide a poor detector.** On CICIoT2023, the LSTM caught 95% of attacks but also flagged 90% of benign traffic. An ROC-AUC near 0.5 shows it could barely tell them apart.
- **The models failed in different ways.** The LSTM caught more attacks but raised more false alarms. The GAN kept false alarms near the 5% target but missed more attacks.
- **Benign traffic shifts.** On IoT-23, the LSTM's false positive rate was 20.7% against a design target of about 5%, because benign test traffic differed from the validation traffic.

## Limitations

- Results on CICIoT2023 are close to random for both models.
- About 91% of the attack samples in the LSTM's IoT-23 test set are one botnet type (Okiru), so 100% recall should not be read as general performance.
- Some categories are very small, such as 102 brute-force samples in the LSTM's IoT-23 test set.
- GAN training was unstable, with the discriminator overpowering the generator.
- The threshold is fixed and does not adapt to changing traffic.

## Repository contents

| File | Description |
|---|---|
| `LSTM_Model_CICIoT2023_Dataset_(DHAFIN).ipynb` | LSTM autoencoder on CICIoT2023 |
| `LSTM_Model_for_Aposemat2023_Dataset.ipynb` | LSTM autoencoder on Aposemat IoT-23 |
| `GAN Model CICIoT2023.ipynb` | GAN on CICIoT2023 |
| `GANs_Model_APOSEMAT.ipynb` | GAN on Aposemat IoT-23 |
| `TheiaFinal.zip` | Compiled Windows demo app (C#/WPF) that replays pre-scored traffic and displays alerts |

The LSTM notebooks are large (over 20 MB) and may not preview on GitHub. Download them or open them in Google Colab.

## Running the notebooks

The datasets are not included. Get them from the original providers:

- [CICIoT2023](https://www.unb.ca/cic/datasets/iotdataset-2023.html), Canadian Institute for Cybersecurity
- [Aposemat IoT-23](https://www.stratosphereips.org/datasets-iot23), Stratosphere Laboratory

We used CSV versions of both, so the original downloads may need converting first.

1. Open a notebook in [Google Colab](https://colab.research.google.com/) and select a GPU runtime.
2. Put the CSV files where the notebook expects them, or edit the paths:

| Notebook | Expected files |
|---|---|
| LSTM, CICIoT2023 | `/content/train.csv`, `/content/test.csv` |
| LSTM, IoT-23 | `/content/Aposemat IoT23 Dataset.csv` |
| GAN, CICIoT2023 | `train.csv`, `test.csv` in the top level of Google Drive |
| GAN, IoT-23 | `iot23_combined_new.csv` in the top level of Google Drive |

3. Run the cells in order.

**Demo app:** on Windows, install the .NET 10 Desktop Runtime, extract `TheiaFinal.zip` and run `WpfApp1.exe`. Keep `demo_replay.csv` in the same folder.

## Team

| Member | Role |
|---|---|
| Hayden Chuang | Team leader, GAN lead |
| Dhafin Andriyanto | LSTM lead |
| Jordan Tsangarakis | Visualisation app lead, LSTM |
| Jerell Bohol | LSTM |
| Martin Ho | GAN |
| Justin Aberca | GAN |

## Future work

- Use the same data splits and attack categories for both models
- Rebuild the CICIoT2023 splits so benign traffic is consistent across training, validation and testing
- Replace the fixed threshold with an adaptive one
- Explore a hybrid LSTM-GAN model
- Test on live or streaming IoT traffic

## References

- Bashar, M. A., & Nayak, R. (2023). *ALGAN: Time series anomaly detection with adjusted-LSTM GAN*. arXiv. https://arxiv.org/abs/2308.06663
- Neto, E. C. P., Dadkhah, S., Ferreira, R., Zohourian, A., Lu, R., & Ghorbani, A. A. (2023). CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment. *Sensors*.
- Stratosphere Laboratory. (2020). *Aposemat IoT-23: A labeled dataset with malicious and benign IoT network traffic*. https://www.stratosphereips.org/datasets-iot23
