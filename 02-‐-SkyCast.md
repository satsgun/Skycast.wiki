SkyCast is an agentic AI weather application that lets users ask about the weather in plain, natural language and responds with the right information at the right level of detail. Rather than returning a fixed dashboard of numbers, SkyCast interprets the intent behind each question — whether it calls for current conditions, an hourly outlook, or a multi-day forecast — and leads with a direct answer before showing the supporting data. 
        Behind the conversational interface, an agentic pipeline decomposes each query into the weather data it requires, plans the necessary data lookups, and executes them against a live weather provider, streaming its progress so the reasoning stays visible. The result is a weather app that behaves less like a data readout and more like a friendly expert: it asks for clarification when a location is ambiguous, fails gracefully when data is unavailable, and tailors every response to the question actually asked.


<p align="center">
<img alt="Empty / first-load state: current conditions shown immediately, with four starter-question chips that teach the agent's range." src="https://github.com/user-attachments/assets/e082e2eb-5660-4f90-af54-3ba4dda22587" />
</p>

<p align="center">
<img alt="Primary query response: the agent answers "Likely yes" before showing the forecast card and hourly strip, with the 6 PM rain hour highlighted." src="https://github.com/user-attachments/assets/3f27717f-a5d9-4e04-99d6-3cbe7ac73ad7"/>
</p>

<img width="832" height="600" alt="skycast-architecture" src="https://github.com/user-attachments/assets/e2f52ddd-6f30-4124-a6be-7a50b4056740" />

