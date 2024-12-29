**Bot** - is the main entity in the system - for bot system will get indicators information, bots contain data about profit level(for second order in trade), hight profit(when system signals for high profit treshold), low profit(when system signals for low profit treshold), market pair, deposit and flag is bot running or not.

TABLE 
* market_pair - symbol for pair in binance system;
* is_running - signals to system is bot trading or not;
* deadline_minutes - minutes after tralling will be applied only for first order in a trade;
* deposit - amount that **!!!SHOULD BE AT BINANCE SPOT WALLET IN BOTH - USDT AND COIN FROM PAIR!!!** So if your deposit is 15 for pair BTCUDST than you should have 15 usdt and BTC in 15 usdt equivalent - this will allow bot to make first order in trade in any side - SELL or BUY;
* strategy_id - id of initial strategy in case _long-term_ indicators will not show any potential way. Can be userd by bot only for initial order for first trade. After it _long-term_ indicators will signal;
* profit_config_id - config that contains data about profit for paticular bot - profit level(for second order in trade), hight profit(when system signals for high profit treshold), low profit(when system signals for low profit treshold);

SYSTEM

When bot is created system will collect RSI info, hight, low levels, price, volume and etc for future orders. **!!!It is better to allow bot collect information for some period of time(6 hours is the best) before start trading!!!**

