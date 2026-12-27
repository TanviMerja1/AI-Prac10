# AI-Prac10
Basic Chatbot Development - Lab 2


from transformers import pipeline

print("###################################")
print(" AI CHATBOT PRE-TRAINED MODEL ")
print("###################################")

# Load pre-trained conversational model
chatbot = pipeline(
    "text-generation",
    model="gpt2"
)

print("Chatbot is ready!")
print("Type 'bye' to exit.\n")

while True:

    user_input = input("You: ")

    if user_input.lower() == "bye":
        print("Bot: Goodbye! Have a great day.")
        break

    # Generate response
    response = chatbot(
        user_input,
        max_length=50,
        num_return_sequences=1
    )

    print("\nBot:")
    print(response[0]["generated_text"])
    print()
