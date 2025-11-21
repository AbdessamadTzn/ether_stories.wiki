Welcome to the ether_stories wiki!
Test your API:
```
import requests

# Replace with your actual Groq API key
api_key = "API_KEY"

url = "https://api.groq.com/openai/v1/audio/speech"  # Endpoint for Groq :contentReference[oaicite:0]{index=0}

headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json",
}

body = {
       #JSON
}

response = requests.post(url, json=body, headers=headers)

print("Status code:", response.status_code)

else:
    print("Error response:", response.text)

```
