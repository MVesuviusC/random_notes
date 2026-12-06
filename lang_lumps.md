# Langchain and langraph notes

## Langchain
Make an .env file with api keys for your choice of model provider
Load in with
    from dotenv import load_dotenv
    load_dotenv()

Make an agent with create_agent()
    - model - Text description of model
        for gemini use something like ""google_genai:gemini-3.5-flash-lite"
    - tools
        - define as functions with @tool decorator
        - return text that is passed to the agent
    - checkpointer
        - method to use to let the agent have memory (InMemorySaver())
    - system_prompt
        - Description sent to the agent describing it's role


Run an agent with agent.invoke()
    - pass a dictionary with
        "messages":
            - HumanMessage(content = "stuff here")
            - Content is either a string or a list of dictionaries specifying type and content
    - Get back a dictionary
        "messages" is a list of alternating HumanMessage and AIMessage objects in order of generation


### useful subfunctions

def get_image(img_file):
    img_bytes = Path(img_file).read_bytes()
    img_b64 = base64.b64encode(img_bytes).decode("utf-8")
    return img_b64

def make_image_message(img_file, text):
    multimodal_question = HumanMessage(content=[
        {"type": "text", "text": text},
        {"type": "image", "base64": get_image(img_file), "mime_type": "image/png"}
    ])
    return multimodal_question

def last_response(agent_response):
    return agent_response["messages"][-1].text

