1. requirements.txt
Crie este arquivo para que outros usuários saibam o que instalar.
text
crewai
langchain_openai
langchain_community
duckduckgo-search
python-dotenv
Use o código com cuidado.
2. main.py
Este é o código principal. Ele está configurado para ler a chave de API de um arquivo .env (prática recomendada de segurança).
python
import os
from dotenv import load_dotenv
from crewai import Agent, Task, Crew, Process
from langchain_openai import ChatOpenAI
from langchain_community.tools import DuckDuckGoSearchRun

# Carrega variáveis de ambiente (API Keys)
load_dotenv()

# Inicializa ferramenta de busca
search_tool = DuckDuckGoSearchRun()

class AgenciaAutomacao:
    def __init__(self):
        # Define o modelo de linguagem (LLM)
        self.llm = ChatOpenAI(
            model="gpt-4-turbo",
            temperature=0.7
        )

    def criar_agentes(self):
        # Agente 1: Especialista em Pesquisa e Integrações
        self.pesquisador = Agent(
            role='Analista de Automação',
            goal='Identificar as melhores ferramentas e APIs para o fluxo de {processo}',
            backstory='Expert em arquitetura de sistemas e integrações SaaS (Zapier, Make, APIs REST).',
            tools=[search_tool],
            verbose=True,
            allow_delegation=False,
            llm=self.llm
        )

        # Agente 2: Arquiteto de Fluxo de Trabalho
        self.escritor = Agent(
            role='Engenheiro de Processos',
            goal='Desenvolver um guia técnico detalhado para automatizar o {processo}',
            backstory='Especialista em transformar fluxos manuais em pipelines automatizados eficientes.',
            verbose=True,
            allow_delegation=False,
            llm=self.llm
        )

    def definir_tarefas(self):
        # Tarefa de Pesquisa
        self.t1 = Task(
            description=(
                "Analise o processo de '{processo}'. "
                "1. Identifique 3 ferramentas/APIs essenciais. "
                "2. Liste os gatilhos (triggers) e ações necessárias."
            ),
            expected_output="Um relatório técnico com ferramentas sugeridas e lógica de integração.",
            agent=self.pesquisador
        )

        # Tarefa de Documentação
        self.t2 = Task(
            description=(
                "Com base na pesquisa, crie um roteiro de implementação. "
                "Inclua o passo a passo da automação e dicas para aumentar a produtividade."
            ),
            expected_output="Um guia prático em formato Markdown pronto para implementação.",
            agent=self.escritor
        )

    def executar(self, processo_alvo):
        self.criar_agentes()
        self.definir_tarefas()

        # Orquestração do fluxo
        equipe = Crew(
            agents=[self.pesquisador, self.escritor],
            tasks=[self.t1, self.t2],
            process=Process.sequential,
            verbose=True
        )

        return equipe.kickoff(inputs={'processo': processo_alvo})

if __name__ == "__main__":
    print("### Iniciando Agente de Automação ###")
    processo = input("Qual processo você deseja automatizar hoje? (ex: Postagem em Redes Sociais, Onboarding de Clientes): ")
    
    agencia = AgenciaAutomacao()
    resultado = agencia.executar(processo)
    
    print("\n\n########################")
    print("## RESULTADO DO FLUXO ##")
    print("########################\n")
    print(resultado)
Use o código com cuidado.
3. .env
Atenção: Adicione este arquivo ao seu .gitignore para não subir sua chave para o GitHub!
text
OPENAI_API_KEY=sua_chave_aqui
Use o código com cuidado.
4. README.md (Sugestão para o GitHub)
markdown
# 🤖 AI Workflow Automation Agent

Este projeto utiliza **CrewAI** e **LangChain** para criar uma equipe de agentes autônomos que pesquisam, planejam e documentam a automação de fluxos de trabalho complexos.

## 🚀 Como usar
1. Clone o repositório.
2. Instale as dependências: `pip install -r requirements.txt`.
3. Adicione sua `OPENAI_API_KEY` no arquivo `.env`.
4. Execute o agente: `python main.py`.

## 🛠️ Tecnologias
- Python 3.10+
- CrewAI (Orquestração de Agentes)
- LangChain (Ferramentas de IA)
- OpenAI GPT-4
