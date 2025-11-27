import datetime

def daily_task():
    # Get today's date
    today = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    # Perform a small calculation
    result = sum([i for i in range(1, 51)])

    # Log result
    message = f"Daily log: {today} | Calculation result: {result}"
    print(message)

    # Save to a text file
    with open("daily_log.txt", "a") as f:
        f.write(message + "\n")

if __name__ == "__main__":
    daily_task()
