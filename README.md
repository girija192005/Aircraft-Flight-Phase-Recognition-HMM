# Aircraft Flight Phase Recognition Using HMM

## Project Overview
This project demonstrates the use of a Hidden Markov Model (HMM) to identify aircraft flight phases using aviation flight data.

## Objectives
- Analyse aircraft flight data.
- Identify different flight phases.
- Apply a Gaussian Hidden Markov Model.
- Study hidden states and transition probabilities.

## Flight Phases
- Climbing
- Cruising
- Descending
- Approach

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- hmmlearn
- Jupyter Notebook

## Dataset
The project uses 116 flight observations from an Airbus A319 flight.

Features include:
- Altitude
- Ground Speed
- Vertical Rate
- Flight Direction

Flight-phase labels were generated using simple rules based on altitude and vertical rate.

## Model
Gaussian Hidden Markov Model (GaussianHMM)

- Number of hidden states: 4
- Covariance type: Diagonal
- Maximum iterations: 100

## Results
- Training-data accuracy: 87.93%
- Stronger identification of Climbing and Cruising.
- Difficulty identifying Descending and Approach.

## Limitations
- Small dataset containing only one flight.
- Rule-generated labels rather than verified flight-phase annotations.
- Only two Approach observations.
- Evaluation was performed on the training observations, not an independent test set.

## Conclusion
This project demonstrates how Hidden Markov Models can analyse sequential aircraft data and identify patterns associated with flight phases.
## Visualizations

### 1. Aircraft Vertical Rate
![Vertical Rate](images/vertical_rate.png)

### 2. HMM Flight Phase Prediction
![HMM Prediction](images/hmm_prediction.png)
