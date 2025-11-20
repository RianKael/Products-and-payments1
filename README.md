# Products-and-payments1
“iOS app using Realm for product and payment management.
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Your API is live!"}

@app.get("/hello")
def hello(name: str):
    return {"message": f"Hello, {name}!"}