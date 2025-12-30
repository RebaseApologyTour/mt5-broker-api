# mt5-broker-api

MT5 Broker API Connector Codebase

https://angrybroker.com/ clone

### Tagline

> Run your own forex brokerage without expensive third-party providers. Eliminate monthly fees and save thousands $.
No need to pay monthly fees to other companies for API access | Bonus Trader Room mockups included!

## Web Services Component

Sits between the MT5 DLL wrapper binary and your trader's room. Provides RESTful API endpoints for account management, trading operations, and real-time data streaming. 

## MT5 DLL Binary Wrapper

Core C++ component that wraps proprietary MT5 DLL methods. Provides clean, documented interfaces for all trading operations. 

## Client Windows Application

Desktop application that emulates MT5 terminal functionality. Called by PHP scripts to execute trades and retrieve market data.
