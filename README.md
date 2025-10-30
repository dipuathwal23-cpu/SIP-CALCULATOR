# SIP-CALCULATOR
SIP CALCULATOR
import math

def sip_calculator(monthly_investment, annual_rate, investment_years):
    """
    Calculates the estimated maturity amount for a Systematic Investment Plan (SIP).

    Args:
        monthly_investment (float): The fixed amount invested every month (P).
        annual_rate (float): The expected annual rate of return (as a percentage, e.g., 12 for 12%).
        investment_years (int): The total number of years for the investment.

    Returns:
        tuple: A tuple containing (Future Value, Total Invested Amount, Estimated Returns).
    """

    # 1. Convert annual rate (percentage) to monthly rate (decimal)
    # i = ((1 + Annual_Rate)^(1/12)) - 1
    # Using the simpler approximation: i = Annual_Rate / 12 / 100
    # For a precise compounding effect, we use the correct method:
    try:
        periodic_rate = ((1 + (annual_rate / 100))**(1/12)) - 1
    except ValueError:
        return "Error: Annual rate must be a valid number.", 0, 0

    # 2. Calculate the total number of payments (months)
    number_of_payments = investment_years * 12 # n

    # 3. Apply the SIP Future Value Formula:
    # M = P * ({[1 + i]^n – 1} / i) * (1 + i)
    if periodic_rate == 0:
        # Avoid division by zero if rate is 0
        future_value = monthly_investment * number_of_payments
    else:
        future_value = monthly_investment * (((1 + periodic_rate)**number_of_payments - 1) / periodic_rate) * (1 + periodic_rate)

    # 4. Calculate total invested amount
    total_invested = monthly_investment * number_of_payments

    # 5. Calculate estimated returns (Wealth Gain)
    estimated_returns = future_value - total_invested

    # Round all values to two decimal places
    future_value = round(future_value, 2)
    total_invested = round(total_invested, 2)
    estimated_returns = round(estimated_returns, 2)

    return future_value, total_invested, estimated_returns

# --- Example Usage ---

# 1. Get user input
try:
    sip_amount = float(input("Enter Monthly SIP Amount (P): "))
    expected_return = float(input("Enter Expected Annual Rate of Return (in %): "))
    tenure_years = int(input("Enter Investment Duration (in years): "))
except ValueError:
    print("Invalid input. Please enter numbers for amount and rate, and an integer for years.")
    exit()

# 2. Run the calculation
future_value, total_invested, estimated_returns = sip_calculator(
    sip_amount,
    expected_return,
    tenure_years
)

# 3. Display the results
print("\n--- SIP Calculation Results ---")
print(f"**Monthly SIP Amount:** ₹{sip_amount:,.2f}")
print(f"**Investment Duration:** {tenure_years} years")
print(f"**Expected Annual Return:** {expected_return}%")
print("---------------------------------")
print(f"**Total Amount Invested:** ₹{total_invested:,.2f}")
print(f"**Estimated Returns (Wealth Gained):** ₹{estimated_returns:,.2f}")
print(f"**Total Maturity Value:** ₹{future_value:,.2f}")
print("---------------------------------")
