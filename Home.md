# Welcome to the EquityTools wiki

<img width="153" height="153" alt="jonathan_starr_headshot_small" src="https://github.com/user-attachments/assets/323fa881-15ec-4392-a2a8-623fcebd7bc8" />

Please visit me on LinkedIn: <https://www.linkedin.com/in/jonathan-starr-profile/>

## Project Overview

EquityTools is a collection of quantitative finance related Jupyter notebooks covering stock DCF valuation, volatility modeling, option pricing, and predictive analytics.

## How to Contribute

1.  **Star this repository**
    If you find this project useful, please consider giving it a ★
    It helps others discover the project and shows support for continued development.

2.  **Open an Issue**

    Use the GitHub Issues tab to:

    - Report Bugs
    - Request new features.
    - Suggest improvements
    - Ask questions about the notebooks.

3. **Submit a Pull Request**

4. **Add a New Notebook**

5. **Improve Documentation**

Thank you for making EquityTools better!

## Roadmap

### Simulation of Returns

The next tool to be added will allow a user to specify a portfolio of equities and the timeframe of the investment, and the notebook will simulate returns based on the estimated alpha and beta for each component of the portfolio.  

This will require extra portfolio functionality.

- Create a function in modeling.py that will calculate the Weighted Average Cost of Capital for one stock from its downloaded yFinance data.

- Create a function in modeling.py that will take an array of stocks and their quantities in a portfolio and return their weighted Beta and their weighted WACC and their weighted implied growth rate based on their weighted Beta.

- Create a function in modeling.py that will provide a monthly simulation using data from the bullets above and the norms_incv implementation already created.

- Create a function in that will plot 5 simulations in line drawing charts in plotting.py module.

The output will be a histogram of returns for the end of the investment timeframe.


