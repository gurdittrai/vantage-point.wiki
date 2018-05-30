Vantage Point lets you acquire and display real time data on stocks. This is currently limited to real time daily closing price, trading volume as well as simple moving average over a 50 day time period.

Real time stock data is acquired through the AlphaVantage API. 

The GUI for the program is built in Tkinter and the data is displayed using Matplotlib. 

How to use:
1. On the Home Page, enter the symbol of the stock you are trying to acquire data for. For instance; you can search for Apple stock with the symbol AAPL. 
2. Now enter how much data (how many days from the current day) you want to display.

![](https://github.com/gurdittrai/stock-analytics-api/blob/master/Sample%20Pictures/Home.PNG)

3. Now click "Plot" to move on to the plotting page.

4. Click "Fetch Data". The program now sends a request to AlphaVantage and receivies a .JSON file with raw data on the stock of your choice.

5. Click "Plot Data" and the program will display the Stock Price, Simple moving average as well as Volume over the chosen interval. 

![](https://github.com/gurdittrai/stock-analytics-api/blob/master/Sample%20Pictures/Plot%201.png)

6. If you wish to look at a different stock, navigate back to the home page and repeat steps 1-5. No need to restart the program!


