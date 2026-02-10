\# DATA DICTIONARY 



ID - Unique identification code of the insured (an integer number).

Gender - Gender of the insured (M = male, F = female).

Birth\_Date - Date of birth of the insured (DD/MM/YYYY).

Effective\_Date - Effective start date of the contractual relationship between the insurance company and the insured (DD/MM/YYYY).

Capital - Capital at risk of dying (in €)

Renewal\_Date - Date of renewal during the year of the insurance contract (DD/MM/YYYY).

Age - Exact age of the insured, measured in years, at the renewal date (a real number). The time elapsed between the date of birth and the renewal date.

t - Fractional age in years of the insured at the moment of the Renewal\_Date. Number of years elapsed between the date of his/her last birthday and the renewal date (a real number between 0 and 1).

Age\_Actuarial - Age of the insured, measured in whole years, obtained by approximating his/her exact age to the closest integer age (an integer number).

Date\_Birthday - Birthday date in 2009 (DD/MM/YYYY).

x - Time elapsed in years between the start of the year (0:00AM on 1 January) and the moment of the Renewal\_Date (a real number between 0 and 1).

r - Ageing quarter (1 = 1Q, 2= 2Q, 3 = 3Q, 4 = 4Q). Age-quarter of the insured at the time of renewal.

s - Seasonal quarter (1 = Winter, 2= Spring, 3= Summer and 4=Autumn). Season-quarter of the moment of renewal.

Age\_actuarial\_quarter - Age of the insured, measured in years, after approximating his/her exact age to the closest integer age-quarter (a real number).

Month - Month of renewal date (1 = January, 2 = February, 3 = March, 4 = April, 5 = May, 6 = June, 7 = July, 8 = August, 9 = September, 10 = October, 11 = November, 12 = December).



