## Installation and Set-Up

Download the python API bindings with:
```
pip install openai
```

### Get an API key

Follow [these steps](https://platform.openai.com/account/api-keys) to generate an API key. This key will be needed to link and authenticate your OpenAI account with the code. (They use this key to charge you and that make stefan very very sad).

Note: payments are in USD and tax is applied so $5 of tokens is equal to $7.82 CAD.

## Example Program

To start import the openAI bindings and set the API key:

```python
from SuperSecretAPIKey import openAIAPIKey 
import openai

# Set Authentication Key.
openai.api_key = openAIAPIKey
```

A request is formatted like so:
```python
# Create the response.
completion = openai.ChatCompletion.create(
  model="gpt-3.5-turbo",
  messages=[
    {"role": "user", "content": "Say Hello!"}
  ]
)

# Output response.
print(completion.choices[0].message)
```

- You can set the max number of returned tokens with the "*max_token*" parameter.
- You can make the model start sending tokens as soon as they are ready (instead of processing then sending all at once) using the "*stream*" parameter.
- You can set the number of returned responses, or attempts at the same prompt, with the "*n*" parameter.
- You can set randomness of returned responses using the "*temperature*" or "*top_p*" parameters. OpenAI suggests only modifying one of these parameters at a given time and not mixing temperature and top_p adjustments.

For a full list of request parameters, see [this.](https://platform.openai.com/docs/api-reference/chat/create)

### On Speed

The response time of the API is heavily dependant of the complexity of the prompt and the current traffic. The simple hello message in the example code took about 1.4s to execute on my PC. Sources say that there is about a second overhead to receive the first byte from OpenAI and after that, GPT-3.4 will produce 11.8 tokens per second.

The API is also [rate limited](https://platform.openai.com/docs/guides/rate-limits/what-are-the-rate-limits-for-our-api), however for our purposes it is unlikely we will ever hit this limit.

Since 11.8 tokens per second might become a large delay for long prompts, the API as a separate streaming mode. This mode will return tokens as soon as they are ready rather than waiting for the whole response to be generated. An example of steam mode code is as followed:
```python
# Create the response.
completion = openai.ChatCompletion.create(
  model="gpt-3.5-turbo",
  messages=[
    {"role": "user", "content": "Say 'Hello!' 100 times"}
  ],
  stream=True
)

# Output response as they come.
for chunk in completion:
  print(chunk.choices[0].delta)
```

If we can find a text to speech engine which supports a stream input, this could effectively remove the delay from the Open AI API.

For more on steaming mode, read [this example.](https://github.com/openai/openai-cookbook/blob/main/examples/How_to_stream_completions.ipynb)

Futhermore, using python is optional. Requests and responses to OpenAI can be sent and received directly using CLI tools like CURL.

## Other References

- [History of Response Times for Multiple LLM Models](https://gptforwork.com/tools/)
- [History of Response Times of just OpenAI Models](https://www.gptstat.us/)
- [OpenAI API documentation](https://platform.openai.com/docs/api-reference/introduction)
- [OpenAI's Status and Disruption History](https://status.openai.com/)
- [Example of GPT-based Applications](https://github.com/openai/openai-cookbook/tree/main/examples)