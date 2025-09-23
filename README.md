# Hourly Temperature Forecasting with LSTM

Application using an LSTM neural network to forecast hourly temperatures. The system fetches live weather data, trains a model, and presents predictions through a Gradio web app, with plots and tables of actual vs forecasted values for interactive analysis.

---

## Project Structure

- `notebooks/` – Jupyter Notebooks for data analysis, model training and evaluation  
- `requirements.txt` – Python libraries needed to run the project  
- `LICENSE` – MIT Licence for this project  
- `README.md` – this file with overview and instructions

---

## Features

- Fetches **live (or recent) hourly weather data** from a public API.  
- Data cleaning and preparation suited for time-series forecasting.  
- LSTM neural network architecture to model temperature changes hour-to-hour.  
- Evaluation of forecasting performance (error metrics, visual plots).  
- Interactive Gradio web interface to compare actual vs predicted temperatures in both plot and table format.  

---

## Tools & Libraries

- **Python** (3.x) - main programming language 
- **TensorFlow** & **Keras** - define, train, run the LSTM model 
- **pandas** - data loading, cleaning, manipulation 
- **numpy** - numerical operations, arrays 
- **matplotlib** or **seaborn** - plotting / static visualisation 
- **gradio** - build interactive web interface to show results 
- **open-meteo-api** - fetches live or hourly weather data 
- **jupyter** - notebooks for experimentation and presentation 

---

## How to Use

1. **Clone the repository**

   ```bash
   git clone https://github.com/nurulashraf/lstm-weather-hourly-temperature-prediction.git
   cd lstm-weather-hourly-temperature-prediction
    ````

2. **Set up a Python environment**

   It is recommended to use a virtual environment:

   ```bash
   python3 -m venv venv
   source venv/bin/activate    # on Linux/macOS
   # or on Windows: venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Open notebook**

   Launch Jupyter:

   ```bash
   jupyter notebook
   ```

   or

   ```bash
   jupyter lab
   ```

   Then open the notebook in the `notebooks/` folder.

5. **Run Gradio app**

   * In the Gradio app you’ll be able to input or select certain parameters (if any), see forecasted vs actual temperatures in charts and tables.

---

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for full details.

