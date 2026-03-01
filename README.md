# oil-botimport requests
import time
from telegram import Bot
from flask import Flask
from threading import Thread

TOKEN = "ТВОЙ_TOKEN"   # встав сюди свій TOKEN від BotFather
CHAT_ID = "ТВОЙ_CHAT_ID"  # встав сюди свій Chat ID
bot = Bot(token=TOKEN)

# Web server для Render
app = Flask('')
@app.route('/')
def home():
    return "Bot is alive"
def run():
    app.run(host='0.0.0.0', port=10000)
Thread(target=run).start()

# логіка сигналів
prices = []
def get_oil_price():
    url = "https://api.coingecko.com/api/v3/simple/price?ids=brent-crude-oil&vs_currencies=usd"
    data = requests.get(url).json()
    return data["brent-crude-oil"]["usd"]

while True:
    try:
        price = get_oil_price()
        prices.append(price)
        if len(prices) > 12:
            prices.pop(0)
        if len(prices) == 12:
            change = ((prices[-1]-prices[0])/prices[0])*100
            if change > 2:
                bot.send_message(chat_id=CHAT_ID, text=f"🚨 OIL UP {change:.2f}% → SHORT BTC")
            elif change < -2:
                bot.send_message(chat_id=CHAT_ID, text=f"🚨 OIL DOWN {change:.2f}% → LONG BTC")
        time.sleep(300)
    except Exception as e:
        print(e)
        time.sleep(60)
