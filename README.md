class Rahul:
    def __init__(self):
        self.name = "Rahul S"
        self.role = "Generative AI Engineer"
        self.location = "India"
        self.degree = "B.Tech, Artificial Intelligence & Data Science"
        self.college = "Saranathan College of Engineering"

        self.stack = {
            "languages": ["Python", "JavaScript", "HTML", "CSS", "SQL"],
            "genai": ["LangChain", "LangGraph", "RAG", "GraphRAG",
                      "Multi-Agent Systems", "Prompt Engineering",
                      "RAGAS", "LangSmith"],
            "vector_graph_db": ["ChromaDB", "Qdrant", "Neo4j"],
            "backend": ["FastAPI", "Streamlit", "Celery", "Redis"],
            "devops": ["Docker", "Git", "GitHub"]
        }

        self.currently_learning = [
            "Cloud Deployment (AWS / GCP)",
            "Advanced Agentic AI Workflows",
            "LLM Fine-Tuning",
            "Multimodal AI Systems"
        ]

        self.fun_fact = "I once modeled a RAG retrieval pipeline " \
                         "as a Minecraft storage room to finally get it to click."

    def motto(self):
        return "Ship it, understand it, then explain it in an interview."


if __name__ == "__main__":
    me = Rahul()
    print(me.motto())
