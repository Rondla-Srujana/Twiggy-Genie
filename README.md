# Twiggy-
# Twiggy Genie

Order food by chatting. It works in our own web chat, and in AI apps that support MCP.

**Live link:** https://twiggy-genie-ous1.onrender.com

## Test logins
- veg@demo.twiggy / demo1234 (vegetarian, peanut allergy, Bengaluru)
- jain@demo.twiggy / demo1234 (Jain, gluten allergy, Mumbai)

## How to run it
You need Python 3.13.

```
pip install -r requirements.txt
cp .env.example .env
python run.py
```

Add your Gemini or Groq key in `.env`, then open http://127.0.0.1:8000

## Get a test token
```
curl -X POST https://twiggy-genie-ous1.onrender.com/api/eval/token -H "Content-Type: application/json" -d '{"diet":"veg","allergens":["peanut"],"city":"Bengaluru","budget":500}'
```
Use this token as the bearer token for `/mcp`.

## What it does
- Sign up, log in and save your diet and allergies
- Search restaurants, add to cart, order, track and cancel
- Never adds food you are allergic to
- Orders only after you say "yes"
- Asks twice if the total is above ₹2,000

## Feature status
- M1 to M5: built
- M6 evals: script is ready, results not added yet
- Live order tracking: built
- Chat replies: tool steps show live, the answer comes all at once
- Remembering past orders: basic
- Bonus features: none

## Limits
- Distance is measured from the city centre unless a location is given
- No delivery fee or tax
- On free hosting, new accounts and orders are lost on restart
