# 📝 Next Word Prediction using LSTM (Shakespeare’s Hamlet)

This project implements a **Next Word Prediction** model using **LSTM (Long Short-Term Memory)** neural networks.  
The model is trained on Shakespeare's *Hamlet* text and can predict the next word given a sequence of input words.

---

## 📌 Project Overview
- Preprocess Shakespeare’s *Hamlet* text into sequences of tokens.  
- Train an **LSTM-based language model** to learn word patterns.  
- Save the trained model and tokenizer for later use.  
- Provide a function to predict the **next word** for a given input phrase.  

---

## ⚙️ Tech Stack
- **Python 3**
- **TensorFlow / Keras** – Deep learning framework
- **NumPy** – Numerical computations
- **Scikit-learn** – Train-test split
- **Pickle** – Save and load tokenizer

---

## 📂 Project Structure
📁 Next-Word-Prediction
│── hamlet.txt # Dataset (Shakespeare's Hamlet)
│── next_word_lstm.h5 # Trained LSTM model (generated after training)
│── tokenizer.pickle # Saved tokenizer (generated after training)
│── main.py # Main script (training + prediction)
│── README.md # Project documentation


---

## 🚀 How It Works
1. **Data Preprocessing**
   - Load Hamlet text and tokenize words.
   - Create input-output sequences for training.
   - Pad sequences to uniform length.

2. **Model Architecture**
   - Embedding layer (word → vector)
   - Two stacked **LSTM layers** with Dropout
   - Dense softmax layer (predict next word)

3. **Training**
   - Loss: `categorical_crossentropy`
   - Optimizer: `Adam`
   - Early stopping to avoid overfitting

4. **Prediction**
   - Input a phrase → model predicts the most probable **next word**.

---
📊 Example Output
Input text:  "to be or not to be"
Predicted next word: "that"

## ▶️ Usage

### 1. Clone the repository
```bash
git clone https://github.com/your-username/next-word-prediction.git
cd next-word-prediction
