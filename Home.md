Welcome to the DCF-calculator wiki!

# Method Summary (in dcffunctions.py library)

`Import dcffunctions as d`, and call the method as `d.method()`


Method name|Type|Description
|-|-|-|
`arrayRatio(numerator, denominator)`|float|Returns the average ratio of numerator [list of string elements] to denominator [list of string elements]
`avg_tax_rate(tax_list, ebt_list)`|float|Returns average tax rate of the tax_expense over taxable income.
`cwc(caBeg, caEnd, clBeg, clEnd)`|float|Returns change in working capital
`fcf(ebit, atr, dep, amor, cwc, capex)`|float|Returns free cash flow of current year (Year 0)
`five_year_fcf(FCF [, growth_rate=0.25]`)|list(float)|Returns 5 year cashflow projection in a list of float elements calculated from estimated short term growth rate and free cash flow.
`re(rm, rf, beta)`|float|Returns cost of equity using CAPM formula
`rd(intexp, LTD)`|float|Returns cost of debt. Parameters are in list of float elements format.
`wacc(marketcap, lastD, atr, re, rd)`|float|Returns weighted average cost of capital
`tv(five_year_fcf, wacc [, g=0.03])`|float|Returns the terminal value using Gordon Growth formula
`dcf(five_year_fcf, wacc, tv)`|float|Returns expected present value of company based on discounted cash flows valuation model.
`target_price(dcf, lastD, numshares)`|float|Returns the target price of the company’s stock based on the DCF valuation
`recommendation( current_price, stdev, target_price)`|string|Compares target price to current price, and returns sell/hold/buy recommendation based on number of standard deviations away from the mean.
`convert(num)`|string|Returns currency formatted string for printing.




# List of Variables (in Company.py object)

Call from **Company** _data_ attribute with `data.['key']`

Variable | Type | Description
|------------|----------|----------------|
|`marketcap`|float|Market Capitalisation|
|`current_price`|float|Latest Previous Close price of company’s stock
|`beta`|float|Company’s Beta from Yahoo Finance
|`numshares`|int|Number of Shares Outstanding
|`intexp`|list(float)|Interest Expense 
|`taxexp`|list(float)|Tax Expense
|`ebt`|list(float)|Earnings Before Tax 
|`lastebit`|float|Latest year’s Earnings before Income and Tax
|`caBeg`|float|Year Beginning Current Assets
|`caEnd`|float|Year End Current Assets
|`clBeg`|float|Year Beginning Current Liabilities
|`clEnd`|float|Year End Current Liabilities
|`TD`|list(float)|Total Debt
|`CD`|list(float)|Current Debt
|`LTD`|list(float)|Total Long Term Debt 
|`lastD`|float|Latest year’s Total Long Term Debt 
|`dep`|float|Depreciation
|`capex`|float|Capital Expenditure
|`amor`|float|Amortisation
|`stdev`|float|Monthly Standard Deviation of company’s stock prices
|`rf`|float|Risk free rate from Federal Reserve
|`rm`|float|Expected market returns from SP500 over 5 years|
