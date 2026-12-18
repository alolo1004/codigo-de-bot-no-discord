
# ============================================================
# PROJETO GAIA - BOT DE CONSCIENTIZAÇÃO AMBIENTAL
# ============================================================


# ============================================================
# 1. IMPORTAÇÃO DAS BIBLIOTECAS
# ============================================================

import os
# Permite acessar arquivos e variáveis do sistema operacional.

import re
# Permite procurar, remover e substituir partes de textos.

import random
# Permite selecionar perguntas e curiosidades aleatoriamente.

import asyncio
# Permite executar tarefas assíncronas sem bloquear o programa.

import tempfile
# Permite criar arquivos temporários, como os áudios da voz Emma.

import discord
# Biblioteca responsável pela comunicação entre Python e Discord.

import requests
# Permite fazer solicitações a sites e APIs externas.

import numpy as np
# Biblioteca utilizada para trabalhar com dados numéricos e imagens.

from PIL import Image
# Permite abrir, converter e redimensionar imagens.

from discord.ext import commands
# Permite criar comandos personalizados para o bot.

from dotenv import load_dotenv
# Permite carregar informações armazenadas no arquivo .env.


# ============================================================
# 2. CARREGAMENTO DAS BIBLIOTECAS OPCIONAIS
# ============================================================

try:
    import edge_tts
    # Biblioteca que transforma textos em fala usando inteligência artificial.

    import pygame
    # Biblioteca utilizada para reproduzir os arquivos de áudio.

    pygame.mixer.init()
    # Inicializa o sistema de áudio do Pygame.

    VOZ_DISPONIVEL = True
    # Informa que o sistema de voz está disponível.

except Exception as erro:
    # Executa este bloco caso ocorra algum problema ao carregar as bibliotecas.

    print("Erro ao iniciar sistema de voz:", erro)

    VOZ_DISPONIVEL = False
    # Permite que o bot continue funcionando sem a narração.


try:
    import tensorflow as tf
    # Biblioteca de inteligência artificial utilizada na classificação de imagens.

    TENSORFLOW_DISPONIVEL = True
    # Informa que o TensorFlow está instalado.

except ImportError:
    # Executa caso o TensorFlow não esteja instalado.

    TENSORFLOW_DISPONIVEL = False
    # Desativa a funcionalidade de classificação de imagens.


try:
    from googletrans import Translator
    # Biblioteca que permite traduzir textos de outros idiomas.

    TRADUTOR_DISPONIVEL = True
    # Informa que o tradutor está disponível.

except ImportError:
    # Executa caso a biblioteca de tradução não esteja instalada.

    TRADUTOR_DISPONIVEL = False
    # Permite que o bot continue sem a tradução automática.


# ============================================================
# 3. CONFIGURAÇÕES GERAIS DO BOT
# ============================================================

load_dotenv()
# Carrega as informações do arquivo .env.

TOKEN = os.getenv("DISCORD_TOKEN")
# Obtém o token do Discord armazenado no arquivo .env.
# Isso evita deixar o token diretamente exposto no código.

PREFIXO = "!"
# Define o símbolo que o usuário precisa digitar antes dos comandos.

MODELO_PATH = "./keras_model.h5"
# Define o caminho do arquivo do modelo de inteligência artificial.

LABELS_PATH = "./labels.txt"
# Define o caminho do arquivo que contém os nomes das classes das imagens.


# ============================================================
# 4. CONFIGURAÇÃO DAS PERMISSÕES DO DISCORD
# ============================================================

intents = discord.Intents.default()
# Carrega as permissões padrão do Discord.

intents.message_content = True
# Permite que o bot leia o conteúdo das mensagens enviadas pelos usuários.


# ============================================================
# 5. CRIAÇÃO DO BOT
# ============================================================

bot = commands.Bot(
    command_prefix=PREFIXO,
    intents=intents
)
# Cria o bot.
# command_prefix define o símbolo dos comandos.
# intents define quais informações o bot pode receber.


quizzes_ativos = set()
# Cria um conjunto para guardar os usuários que estão participando de um quiz.
# Isso impede que uma pessoa execute vários quizzes ao mesmo tempo.


# ============================================================
# 6. CONFIGURAÇÕES DO SISTEMA DE VOZ EMMA
# ============================================================

VOZ_GAIA = "en-US-EmmaMultilingualNeural"
# Define o nome da voz artificial utilizada pelo GAIA.

VELOCIDADE_VOZ = "+15%"
# Aumenta a velocidade da fala em 15%.

VOLUME_VOZ = 0.60
# Define o volume da reprodução em 60%.

voz_lock = asyncio.Lock()
# Cria um bloqueio para impedir que dois áudios sejam reproduzidos juntos.


# ============================================================
# 7. LIMPEZA DOS TEXTOS ANTES DA NARRAÇÃO
# ============================================================

def limpar_texto(texto):
    # Recebe uma mensagem e prepara o texto para ser falado.

    texto = re.sub(r"https?://\S+", "", texto)
    # Remove links da mensagem.

    texto = re.sub(r"<@!?\d+>", "", texto)
    # Remove menções a usuários do Discord.

    texto = re.sub(r"<#[0-9]+>", "", texto)
    # Remove referências a canais do Discord.

    texto = re.sub(r"[*_`~]", "", texto)
    # Remove símbolos utilizados para formatação do Discord.

    texto = re.sub(
        r"[^\w\s.,!?;:()áéíóúâêôãõçÁÉÍÓÚÂÊÔÃÕÇ-]",
        "",
        texto
    )
    # Remove emojis e símbolos que não precisam ser pronunciados.

    return texto.strip()
    # Retira espaços extras do começo e do final e devolve o texto.


# ============================================================
# 8. FUNÇÃO DE NARRAÇÃO
# ============================================================

async def falar(texto):
    # Transforma uma mensagem de texto em áudio usando a voz Emma.

    if not VOZ_DISPONIVEL:
        # Verifica se as bibliotecas de áudio estão disponíveis.
        return

    texto = limpar_texto(texto)
    # Limpa o texto antes de enviá-lo para a inteligência artificial.

    if not texto:
        # Verifica se sobrou algum conteúdo para narrar.
        return

    arquivo_temporario = None
    # Guarda o caminho do arquivo de áudio que será criado.

    async with voz_lock:
        # Impede que outro áudio comece antes do término deste.

        try:
            with tempfile.NamedTemporaryFile(
                suffix=".mp3",
                delete=False
            ) as arquivo:
                # Cria um arquivo temporário para armazenar o áudio.

                arquivo_temporario = arquivo.name
                # Guarda o caminho do arquivo criado.

            comunicacao = edge_tts.Communicate(
                text=texto,
                voice=VOZ_GAIA,
                rate=VELOCIDADE_VOZ
            )
            # Configura a geração do áudio.
            # Define o texto, a voz Emma e a velocidade da fala.

            await comunicacao.save(arquivo_temporario)
            # Gera o áudio e salva no arquivo temporário.

            pygame.mixer.music.load(arquivo_temporario)
            # Carrega o arquivo de áudio no Pygame.

            pygame.mixer.music.set_volume(VOLUME_VOZ)
            # Ajusta o volume da reprodução.

            pygame.mixer.music.play()
            # Inicia a reprodução do áudio.

            while pygame.mixer.music.get_busy():
                # Verifica se o áudio ainda está sendo reproduzido.

                await asyncio.sleep(0.1)
                # Aguarda um pequeno intervalo sem bloquear o bot.

        except Exception as erro:
            # Captura possíveis erros durante a geração ou reprodução do áudio.

            print("Erro na voz da GAIA:", repr(erro))
            # Mostra o erro no terminal para facilitar a identificação.

        finally:
            # Este bloco é executado mesmo se ocorrer um erro.

            try:
                pygame.mixer.music.stop()
                # Interrompe a reprodução, caso ainda esteja ativa.

                pygame.mixer.music.unload()
                # Libera o arquivo de áudio carregado.

            except Exception:
                pass
                # Ignora erros durante a liberação do áudio.

            if (
                arquivo_temporario
                and os.path.exists(arquivo_temporario)
            ):
                # Verifica se o arquivo temporário existe.

                try:
                    os.remove(arquivo_temporario)
                    # Exclui o arquivo depois de utilizá-lo.

                except OSError:
                    pass
                    # Evita que um erro ao excluir o arquivo encerre o bot.


# ============================================================
# 9. FUNÇÃO PARA ENVIAR MENSAGENS
# ============================================================

async def enviar(ctx, mensagem, narrar=True):
    # Recebe o contexto do Discord e o texto que será enviado.

    await ctx.send(mensagem)
    # Envia a mensagem no canal do Discord.

    if narrar:
        # Verifica se a narração está habilitada para essa mensagem.

        await falar(mensagem)
        # Reproduz a narração utilizando a voz Emma.


# ============================================================
# 10. MENSAGEM DE APRESENTAÇÃO DO GAIA
# ============================================================

MENSAGEM_START = """
🌍 **OLÁ! EU SOU O GAIA!**

Sou uma inteligência artificial criada para informar e conscientizar
as pessoas sobre as mudanças climáticas.

**O QUE POSSO FAZER?**

🌡️ !riscos - Conheça os riscos climáticos.
🔥 !causas - Descubra as causas do aquecimento global.
🌱 !dicas - Receba dicas para ajudar o planeta.
🧠 !quiz - Teste seus conhecimentos com 10 perguntas.
💡 !curiosidade - Descubra curiosidades ambientais.
🔎 !fontes - Consulte fontes confiáveis.
📋 !ajuda - Veja todos os comandos.

**MINHA MISSÃO:**

Ajudar as pessoas a entender os problemas ambientais e descobrir
como podemos proteger nosso planeta.

🌎 O futuro da Terra também depende das nossas escolhas!
"""
# Armazena o texto de apresentação em uma variável.
# Assim, ele pode ser reutilizado no comando !start.


# ============================================================
# 11. COMANDO START
# ============================================================

@bot.command()
# Registra a função como um comando do Discord.

async def start(ctx):
    # Executa quando alguém digita !start.

    await enviar(ctx, MENSAGEM_START)
    # Envia a apresentação e reproduz sua narração.


# ============================================================
# 12. COMANDO AJUDA
# ============================================================

@bot.command()
# Registra o comando !ajuda.

async def ajuda(ctx):
    # Mostra os comandos disponíveis no GAIA.

    mensagem = """
🌍 **CENTRAL DE COMANDOS DO GAIA**

🌡️ !riscos
Mostra os principais riscos das mudanças climáticas.

🔥 !causas
Explica as causas do aquecimento global.

🌱 !dicas
Apresenta atitudes sustentáveis.

🧠 !quiz
Inicia um desafio com 10 perguntas ambientais.

💡 !curiosidade
Apresenta uma curiosidade sobre o planeta.

🔎 !fontes
Mostra fontes de informação confiáveis.

🤖 !start
Apresenta o GAIA.

🎲 !fact
Busca uma curiosidade geral.

🖼️ !check
Analisa uma imagem usando inteligência artificial.
"""
    # Armazena o texto de ajuda na variável mensagem.

    await enviar(ctx, mensagem)
    # Envia o conteúdo e reproduz a narração.


# ============================================================
# 13. COMANDO RISCOS
# ============================================================

@bot.command()
# Registra o comando !riscos.

async def riscos(ctx):
    # Apresenta possíveis consequências das mudanças climáticas.

    mensagem = """
🌡️ **PRINCIPAIS RISCOS DAS MUDANÇAS CLIMÁTICAS**

🌊 Enchentes:
Chuvas extremas podem aumentar o risco de inundações em algumas regiões.

🔥 Ondas de calor:
Temperaturas muito elevadas podem prejudicar a saúde das pessoas.

🏜️ Secas:
Algumas regiões podem enfrentar períodos prolongados sem chuva.

🌳 Incêndios florestais:
Condições mais quentes e secas podem favorecer incêndios.

🌊 Aumento do nível do mar:
O aquecimento contribui para a elevação do nível dos oceanos.

🌾 Agricultura:
Alterações no clima podem prejudicar plantações e a produção de alimentos.

🌍 Conhecer os riscos é o primeiro passo para se preparar e proteger o planeta.
"""
    # Guarda as informações ambientais em uma variável.

    await enviar(ctx, mensagem)
    # Envia as informações e ativa a narração.


# ============================================================
# 14. COMANDO CAUSAS
# ============================================================

@bot.command()
# Registra o comando !causas.

async def causas(ctx):
    # Explica algumas atividades que contribuem para o aquecimento global.

    mensagem = """
🔥 **PRINCIPAIS CAUSAS DO AQUECIMENTO GLOBAL**

🏭 Queima de combustíveis fósseis:
Carvão, petróleo e gás natural liberam gases de efeito estufa.

🌳 Desmatamento:
A retirada de florestas reduz a absorção de dióxido de carbono.

🚗 Transportes:
Veículos que utilizam combustíveis fósseis liberam CO2.

🏭 Indústrias:
Diversos processos industriais emitem gases que contribuem para o aquecimento.

🐄 Agropecuária:
Algumas atividades agrícolas e pecuárias liberam metano e outros gases.

🌍 Essas atividades aumentam a concentração de gases de efeito estufa na atmosfera.
"""
    # Armazena o conteúdo explicativo.

    await enviar(ctx, mensagem)
    # Envia a mensagem e reproduz sua narração.


# ============================================================
# 15. COMANDO DICAS
# ============================================================

@bot.command()
# Registra o comando !dicas.

async def dicas(ctx):
    # Apresenta atitudes que podem ajudar o meio ambiente.

    mensagem = """
🌱 **GAIA — DICAS PARA AJUDAR O PLANETA**

1. 🚰 Evite desperdício de água durante o banho e ao escovar os dentes.

2. 🔌 Desligue aparelhos que não estão sendo utilizados.

3. 🌳 Ajude a preservar árvores e áreas verdes.

4. 🍎 Evite desperdiçar alimentos e aproveite melhor as refeições.

5. 🚲 Utilize bicicleta ou transporte público quando possível.

Pequenas atitudes, quando praticadas por muitas pessoas, podem fazer diferença!
"""
    # Armazena as dicas em uma variável.

    await enviar(ctx, mensagem)
    # Envia as dicas e reproduz a narração.


# ============================================================
# 16. COMANDO FONTES
# ============================================================

@bot.command()
# Registra o comando !fontes.

async def fontes(ctx):
    # Apresenta sites utilizados como referências ambientais.

    mensagem = """
🔎 **FONTES DE INFORMAÇÃO DO GAIA**

🌍 ONU — Mudanças Climáticas
https://www.un.org/pt/climatechange

📘 ONU — Causas e efeitos
https://www.un.org/en/climatechange/science/causes-effects-climate-change

🔬 IPCC — Painel Intergovernamental sobre Mudanças Climáticas
https://www.ipcc.ch/

Essas instituições reúnem informações e pesquisas científicas sobre o clima.
"""
    # Armazena os endereços e a explicação das fontes.

    await enviar(ctx, mensagem)
    # Envia a lista de fontes e narra a mensagem.
    # Os links são removidos automaticamente pela função limpar_texto.


# ============================================================
# 17. BANCO DE CURIOSIDADES AMBIENTAIS
# ============================================================

CURIOSIDADES_AMBIENTAIS = [
    "As florestas ajudam a absorver dióxido de carbono da atmosfera.",
    "Os oceanos absorvem grande parte do excesso de calor do sistema climático.",
    "O efeito estufa natural é essencial para manter a Terra em uma temperatura adequada à vida.",
    "O derretimento de geleiras contribui para a elevação do nível do mar.",
    "A energia solar e a energia eólica são exemplos de fontes renováveis.",
    "O desperdício de alimentos também representa desperdício de água, energia e recursos naturais.",
    "As árvores ajudam a armazenar carbono e contribuem para o equilíbrio dos ecossistemas.",
    "A biodiversidade é importante para a estabilidade dos ecossistemas."
]
# A lista guarda várias curiosidades.
# O comando !curiosidade escolhe uma delas aleatoriamente.


# ============================================================
# 18. COMANDO CURIOSIDADE
# ============================================================

@bot.command()
# Registra o comando !curiosidade.

async def curiosidade(ctx):
    # Executa quando alguém solicita uma curiosidade ambiental.

    fato = random.choice(CURIOSIDADES_AMBIENTAIS)
    # Escolhe uma curiosidade aleatória da lista.

    mensagem = f"""
💡 **CURIOSIDADE AMBIENTAL**

{fato}

🌍 Conhecimento também ajuda a proteger o planeta!
"""
    # Insere a curiosidade escolhida dentro da mensagem.

    await enviar(ctx, mensagem)
    # Envia e narra a curiosidade.


# ============================================================
# 19. FUNÇÃO PARA BUSCAR CURIOSIDADES GERAIS
# ============================================================

def buscar_fato_ingles():
    # Consulta uma API externa que fornece curiosidades aleatórias.

    resposta = requests.get(
        "https://uselessfacts.jsph.pl/random.json",
        timeout=15
    )
    # Faz uma solicitação ao site.
    # timeout define o tempo máximo de espera pela resposta.

    resposta.raise_for_status()
    # Verifica se a solicitação foi concluída sem erro HTTP.

    return resposta.json()["text"]
    # Converte a resposta em dados JSON e retorna o texto da curiosidade.


# ============================================================
# 20. FUNÇÃO DE TRADUÇÃO DAS CURIOSIDADES
# ============================================================

async def buscar_fato():
    # Busca uma curiosidade e tenta traduzi-la para português.

    try:
        fato = await asyncio.to_thread(buscar_fato_ingles)
        # Executa a busca externa sem bloquear o funcionamento do bot.

        if TRADUTOR_DISPONIVEL:
            # Verifica se a biblioteca de tradução foi carregada.

            tradutor = Translator()
            # Cria um objeto responsável por realizar traduções.

            traducao = await tradutor.translate(
                fato,
                src="en",
                dest="pt"
            )
            # Traduz o texto do inglês para o português.

            return traducao.text
            # Retorna o texto traduzido.

        return fato
        # Caso não exista tradutor, retorna o texto original.

    except Exception as erro:
        # Captura erros de internet, API ou tradução.

        print("Erro ao buscar curiosidade:", repr(erro))
        # Exibe o problema no terminal.

        return "Não foi possível buscar uma curiosidade agora."
        # Retorna uma mensagem caso a busca falhe.


# ============================================================
# 21. COMANDO FACT
# ============================================================

@bot.command()
# Registra o comando !fact.

async def fact(ctx):
    # Executa quando o usuário solicita uma curiosidade geral.

    await ctx.send("🔎 Estou procurando uma curiosidade...")
    # Envia uma mensagem avisando que a busca começou.

    fato = await buscar_fato()
    # Chama a função que consulta e traduz a curiosidade.

    await enviar(ctx, "💡 **CURIOSIDADE:**\n" + fato)
    # Apresenta a curiosidade encontrada e reproduz a narração.


# ============================================================
# 22. BANCO DE PERGUNTAS DO QUIZ
# ============================================================

PERGUNTAS = [
    {
        "pergunta": "Qual organização reúne avaliações científicas sobre as mudanças climáticas?",
        "opcoes": [
            "A) IPCC",
            "B) FIFA",
            "C) Comitê Olímpico",
            "D) Organização Mundial do Comércio"
        ],
        "correta": 1,
        "explicacao": "O IPCC reúne e avalia pesquisas científicas sobre as mudanças climáticas."
    },
    {
        "pergunta": "Qual é uma das principais causas do aquecimento global atual?",
        "opcoes": [
            "A) A luz da Lua",
            "B) A queima de combustíveis fósseis",
            "C) O movimento das marés",
            "D) A rotação da Terra"
        ],
        "correta": 2,
        "explicacao": "A queima de carvão, petróleo e gás libera gases de efeito estufa."
    },
    {
        "pergunta": "Qual pode ser uma consequência do aumento da temperatura global?",
        "opcoes": [
            "A) Aumento de ondas de calor",
            "B) Fim da gravidade",
            "C) Desaparecimento dos oceanos",
            "D) Fim das estações do ano"
        ],
        "correta": 1,
        "explicacao": "O aquecimento global aumenta o risco e a intensidade de ondas de calor."
    },
    {
        "pergunta": "Por que o desmatamento contribui para as mudanças climáticas?",
        "opcoes": [
            "A) Porque aumenta a quantidade de árvores",
            "B) Porque reduz a absorção de CO2 pelas florestas",
            "C) Porque elimina todos os gases da atmosfera",
            "D) Porque impede a luz solar"
        ],
        "correta": 2,
        "explicacao": "A perda de florestas reduz a capacidade de absorção de CO2."
    },
    {
        "pergunta": "Qual é um possível impacto das mudanças climáticas?",
        "opcoes": [
            "A) Aumento do risco de enchentes em algumas regiões",
            "B) Fim dos oceanos",
            "C) Aumento da gravidade",
            "D) Desaparecimento dos ventos"
        ],
        "correta": 1,
        "explicacao": "Chuvas extremas podem aumentar o risco de enchentes em algumas regiões."
    },
    {
        "pergunta": "Qual gás é um dos principais responsáveis pelo aquecimento global?",
        "opcoes": [
            "A) Oxigênio",
            "B) Hélio",
            "C) Dióxido de carbono",
            "D) Hidrogênio"
        ],
        "correta": 3,
        "explicacao": "O dióxido de carbono (CO2) é um importante gás de efeito estufa."
    },
    {
        "pergunta": "Qual atitude ajuda a economizar energia?",
        "opcoes": [
            "A) Deixar as luzes acesas",
            "B) Manter aparelhos ligados sem necessidade",
            "C) Usar energia sem controle",
            "D) Apagar as luzes ao sair de um cômodo"
        ],
        "correta": 4,
        "explicacao": "Apagar as luzes quando não são necessárias evita desperdício de energia."
    },
    {
        "pergunta": "O que são gases de efeito estufa?",
        "opcoes": [
            "A) Gases que impedem a gravidade",
            "B) Gases que retêm parte do calor na atmosfera",
            "C) Gases que eliminam o oxigênio",
            "D) Gases que congelam os oceanos"
        ],
        "correta": 2,
        "explicacao": "Esses gases retêm parte do calor na atmosfera. O efeito estufa natural é importante para a vida."
    },
    {
        "pergunta": "Qual atitude ajuda a diminuir o desperdício de água?",
        "opcoes": [
            "A) Deixar a torneira aberta",
            "B) Lavar calçadas com mangueira sem necessidade",
            "C) Tomar banhos muito demorados",
            "D) Fechar a torneira ao escovar os dentes"
        ],
        "correta": 4,
        "explicacao": "Fechar a torneira enquanto escova os dentes evita desperdício de água."
    },
    {
        "pergunta": "Qual transporte pode ajudar a reduzir as emissões por pessoa?",
        "opcoes": [
            "A) Um carro para cada pessoa",
            "B) Carro parado com motor ligado",
            "C) Transporte público",
            "D) Avião para trajetos curtos"
        ],
        "correta": 3,
        "explicacao": "O transporte público pode reduzir as emissões por passageiro."
    }
]
# Cada pergunta é representada por um dicionário.
# O dicionário guarda o enunciado, as alternativas, a resposta correta
# e uma explicação educativa.


# ============================================================
# 23. CLASSIFICAÇÃO DO RESULTADO DO QUIZ
# ============================================================

def classificacao_quiz(acertos):
    # Recebe a quantidade de respostas corretas.

    if acertos == 10:
        # Verifica se o jogador acertou todas as perguntas.

        return "🏆 PROTETOR SUPREMO DO PLANETA!"

    elif acertos >= 8:
        # Verifica se o jogador acertou pelo menos 8 perguntas.

        return "🌟 GUARDIÃO DA TERRA!"

    elif acertos >= 6:
        # Verifica se o jogador acertou pelo menos 6 perguntas.

        return "🌱 DEFENSOR DO MEIO AMBIENTE!"

    elif acertos >= 4:
        # Verifica se o jogador acertou pelo menos 4 perguntas.

        return "🌍 APRENDIZ AMBIENTAL!"

    return "🌿 INICIANTE ECOLÓGICO!"
    # Retorna a classificação para resultados abaixo de 4 acertos.


# ============================================================
# 24. CONVERSÃO DAS RESPOSTAS DO QUIZ
# ============================================================

def converter_resposta(texto):
    # Permite que o usuário responda usando números ou letras.

    texto = texto.strip().upper()
    # Remove espaços extras e transforma as letras em maiúsculas.

    conversao = {
        "A": 1,
        "B": 2,
        "C": 3,
        "D": 4
    }
    # Relaciona cada letra ao número correspondente.

    if texto in conversao:
        # Verifica se a resposta digitada é uma letra válida.

        return conversao[texto]
        # Retorna o número correspondente à letra.

    if texto.isdigit():
        # Verifica se o texto digitado contém apenas números.

        numero = int(texto)
        # Converte o texto em um número inteiro.

        if numero in [1, 2, 3, 4]:
            # Aceita somente números entre 1 e 4.

            return numero
            # Retorna a resposta numérica.

    return None
    # Retorna None quando a resposta não é válida.


# ============================================================
# 25. COMANDO QUIZ
# ============================================================

@bot.command()
# Registra o comando !quiz.

async def quiz(ctx):
    # Inicia o jogo de perguntas e respostas.

    jogador = ctx.author.id
    # Guarda o identificador do usuário que iniciou o quiz.

    if jogador in quizzes_ativos:
        # Verifica se o usuário já está participando de um quiz.

        await ctx.send(
            "⚠️ Você já está participando de um quiz!"
        )
        # Informa que já existe uma partida em andamento.

        return
        # Interrompe a execução para não iniciar outra partida.

    quizzes_ativos.add(jogador)
    # Registra o usuário como participante ativo.

    acertos = 0
    # Inicializa a pontuação em zero.

    try:
        # Inicia o bloco que controla a partida.

        await ctx.send(
            f"""
🌍 **GAIA — DESAFIO AMBIENTAL**

Olá, {ctx.author.mention}!

Você terá 10 perguntas para testar seus conhecimentos sobre o planeta.

⏱️ Tempo por pergunta: 30 segundos.

Digite 1, 2, 3 ou 4 para responder.

Boa sorte!
"""
        )
        # Apresenta as regras do quiz.
        # O quiz não utiliza a função enviar(), portanto não é narrado.

        for numero, pergunta in enumerate(PERGUNTAS, start=1):
            # Percorre todas as perguntas.
            # enumerate também fornece o número da pergunta.

            mensagem = f"""
━━━━━━━━━━━━━━━━━━━━
🧠 **PERGUNTA {numero}/10**

{pergunta["pergunta"]}

{chr(10).join(pergunta["opcoes"])}

⏱️ Você tem 30 segundos.
"""
            # Monta o texto da pergunta e suas alternativas.
            # chr(10) representa uma quebra de linha.

            await ctx.send(mensagem)
            # Envia a pergunta ao canal do Discord.

            def verificar(resposta):
                # Define quais mensagens podem ser consideradas respostas.

                return (
                    resposta.author.id == jogador
                    and resposta.channel.id == ctx.channel.id
                )
                # Aceita somente mensagens do jogador e do canal da partida.

            escolha = None
            # Guarda a resposta selecionada pelo jogador.

            fim_prazo = asyncio.get_running_loop().time() + 30
            # Calcula o momento em que os 30 segundos terminarão.

            while asyncio.get_running_loop().time() < fim_prazo:
                # Continua aguardando enquanto ainda houver tempo.

                tempo_restante = (
                    fim_prazo - asyncio.get_running_loop().time()
                )
                # Calcula quanto tempo ainda resta para responder.

                try:
                    resposta = await bot.wait_for(
                        "message",
                        timeout=tempo_restante,
                        check=verificar
                    )
                    # Aguarda uma mensagem do jogador.
                    # O tempo máximo é o tempo restante da pergunta.

                except asyncio.TimeoutError:
                    # Executa caso o jogador não responda a tempo.

                    break
                    # Encerra a espera pela resposta.

                escolha = converter_resposta(resposta.content)
                # Converte a resposta recebida para um número entre 1 e 4.

                if escolha is not None:
                    # Verifica se a resposta é válida.

                    break
                    # Encerra a espera quando recebe uma resposta válida.

                await ctx.send(
                    "⚠️ Resposta inválida! Digite 1, 2, 3 ou 4."
                )
                # Avisa o jogador quando ele digita algo inválido.

            if escolha == pergunta["correta"]:
                # Compara a resposta com a alternativa correta.

                acertos += 1
                # Aumenta a pontuação em um ponto.

                await ctx.send(
                    "✅ **Você acertou!**\n"
                    f"📘 {pergunta['explicacao']}"
                )
                # Informa que o jogador acertou e explica a resposta.

            else:
                # Executa quando a resposta está errada ou o tempo acabou.

                if escolha is None:
                    # Verifica se o jogador não respondeu.

                    await ctx.send("⏰ Tempo esgotado!")
                    # Informa que o prazo terminou.

                await ctx.send(
                    "❌ **Resposta incorreta!**\n"
                    f"✅ Resposta correta: {pergunta['correta']}\n"
                    f"📘 {pergunta['explicacao']}"
                )
                # Mostra a alternativa correta e sua explicação.

        percentual = acertos * 10
        # Calcula o aproveitamento.
        # Como são 10 perguntas, cada acerto representa 10%.

        await ctx.send(
            f"""
━━━━━━━━━━━━━━━━━━━━
🌎 **RESULTADO FINAL — GAIA**

👤 Jogador: {ctx.author.mention}

🎯 Acertos: {acertos}/10

📊 Aproveitamento: {percentual}%

{classificacao_quiz(acertos)}

Obrigado por participar!

Conhecimento também é uma forma de proteger o planeta. 🌱
"""
        )
        # Apresenta a pontuação e a classificação final.

    finally:
        # Este bloco é executado mesmo se ocorrer um erro na partida.

        quizzes_ativos.discard(jogador)
        # Remove o jogador da lista de quizzes ativos.
        # Isso permite que ele inicie outra partida depois.


# ============================================================
# 26. FUNÇÃO DE CLASSIFICAÇÃO DE IMAGENS
# ============================================================

def get_class(model_path, labels_path, image_path):
    # Recebe os caminhos do modelo, dos rótulos e da imagem.

    if not TENSORFLOW_DISPONIVEL:
        # Verifica se o TensorFlow foi carregado.

        raise RuntimeError("TensorFlow não está instalado.")
        # Interrompe a função caso a biblioteca não esteja disponível.

    modelo = tf.keras.models.load_model(model_path)
    # Carrega o modelo de inteligência artificial treinado.

    with open(labels_path, "r", encoding="utf-8") as arquivo:
        # Abre o arquivo de rótulos no modo de leitura.

        labels = [
            linha.strip()
            for linha in arquivo.readlines()
        ]
        # Lê os nomes das classes e remove espaços e quebras de linha.

    imagem = Image.open(image_path).convert("RGB")
    # Abre a imagem e converte para o formato RGB.

    imagem = imagem.resize((224, 224))
    # Redimensiona a imagem para 224 por 224 pixels.
    # Esse tamanho é o esperado pelo modelo utilizado.

    imagem_array = np.asarray(imagem)
    # Converte a imagem em uma matriz de números.

    imagem_array = (
        imagem_array.astype(np.float32) / 127.5
    ) - 1
    # Converte os valores dos pixels para números decimais.
    # Também normaliza os valores para o intervalo de -1 até 1.

    imagem_array = np.expand_dims(
        imagem_array,
        axis=0
    )
    # Adiciona uma dimensão para representar um lote com uma imagem.

    previsao = modelo.predict(
        imagem_array,
        verbose=0
    )
    # Envia a imagem processada para o modelo.
    # O modelo retorna as probabilidades de cada classe.

    indice = int(np.argmax(previsao))
    # Identifica a posição da classe com maior probabilidade.

    confianca = float(previsao[0][indice])
    # Obtém a probabilidade associada à classe selecionada.

    if indice >= len(labels):
        # Verifica se existe um rótulo para a classe encontrada.

        raise ValueError("Classe sem rótulo correspondente.")
        # Informa o problema caso o rótulo não exista.

    return (
        f"🔎 Resultado: **{labels[indice]}**\n"
        f"📊 Confiança: **{confianca * 100:.2f}%**"
    )
    # Retorna o nome da classe e a confiança estimada pelo modelo.


# ============================================================
# 27. COMANDO CHECK
# ============================================================

@bot.command()
# Registra o comando !check.

async def check(ctx):
    # Executa a análise de imagens solicitada pelo usuário.

    if not ctx.message.attachments:
        # Verifica se o usuário anexou alguma imagem.

        await ctx.send(
            "🖼️ Você esqueceu de enviar uma imagem!"
        )
        # Solicita que o usuário envie uma imagem.

        return
        # Interrompe a execução porque não existe imagem para analisar.

    if not TENSORFLOW_DISPONIVEL:
        # Verifica se a biblioteca de inteligência artificial está disponível.

        await ctx.send(
            "⚠️ O TensorFlow não está instalado."
        )
        # Informa que a classificação está indisponível.

        return
        # Interrompe o comando.

    if not os.path.exists(MODELO_PATH):
        # Verifica se o arquivo do modelo existe.

        await ctx.send(
            "⚠️ Não encontrei o arquivo keras_model.h5."
        )
        # Informa que o modelo não foi encontrado.

        return
        # Interrompe o comando.

    if not os.path.exists(LABELS_PATH):
        # Verifica se o arquivo de rótulos existe.

        await ctx.send(
            "⚠️ Não encontrei o arquivo labels.txt."
        )
        # Informa que o arquivo está faltando.

        return
        # Interrompe o comando.

    for attachment in ctx.message.attachments:
        # Percorre os arquivos anexados à mensagem.

        if (
            not attachment.content_type
            or not attachment.content_type.startswith("image/")
        ):
            # Verifica se o arquivo realmente é uma imagem.

            await ctx.send(
                "⚠️ O arquivo enviado não é uma imagem."
            )
            # Avisa quando o arquivo não é compatível.

            continue
            # Ignora esse arquivo e passa para o próximo anexo.

        caminho_temporario = None
        # Guarda o caminho onde a imagem será salva temporariamente.

        try:
            with tempfile.NamedTemporaryFile(
                suffix=".jpg",
                delete=False
            ) as arquivo:
                # Cria um arquivo temporário para armazenar a imagem.

                caminho_temporario = arquivo.name
                # Guarda o caminho do arquivo criado.

            await attachment.save(caminho_temporario)
            # Baixa o anexo do Discord e salva no computador.

            resultado = await asyncio.to_thread(
                get_class,
                MODELO_PATH,
                LABELS_PATH,
                caminho_temporario
            )
            # Executa a classificação sem bloquear o funcionamento do bot.

            await enviar(ctx, resultado)
            # Envia o resultado e reproduz a narração.

        except Exception as erro:
            # Captura erros durante o processamento da imagem.

            print("Erro ao classificar imagem:", repr(erro))
            # Exibe detalhes do erro no terminal.

            await ctx.send(
                "❌ Não consegui analisar essa imagem."
            )
            # Informa que a classificação não foi concluída.

        finally:
            # Executa a limpeza independentemente do resultado.

            if (
                caminho_temporario
                and os.path.exists(caminho_temporario)
            ):
                # Verifica se o arquivo temporário ainda existe.

                os.remove(caminho_temporario)
                # Exclui a imagem temporária para liberar espaço.


# ============================================================
# 28. EVENTO DE CONEXÃO
# ============================================================

@bot.event
# Registra um evento automático do Discord.

async def on_ready():
    # Executa quando o bot termina de se conectar ao Discord.

    print("================================")

    print("🌍 GAIA CONECTADO COM SUCESSO!")
    # Informa no terminal que o bot está online.

    print("Nome:", bot.user)
    # Mostra o nome da conta do bot.

    print("Prefixo:", PREFIXO)
    # Mostra o prefixo utilizado nos comandos.

    print("Voz Emma disponível:", VOZ_DISPONIVEL)
    # Informa se o sistema de voz foi carregado.

    print("TensorFlow disponível:", TENSORFLOW_DISPONIVEL)
    # Informa se a inteligência artificial está disponível.

    print("================================")


# ============================================================
# 29. TRATAMENTO DE ERROS DOS COMANDOS
# ============================================================

@bot.event
# Registra o evento responsável por tratar erros dos comandos.

async def on_command_error(ctx, erro):
    # Recebe o contexto e o erro ocorrido durante a execução.

    if isinstance(erro, commands.CommandNotFound):
        # Verifica se o usuário digitou um comando inexistente.

        return
        # Não envia mensagem para esse tipo de erro.

    if isinstance(erro, commands.MissingRequiredArgument):
        # Verifica se faltou algum argumento obrigatório.

        await ctx.send(
            "⚠️ Está faltando uma informação para executar esse comando."
        )
        # Informa que falta uma informação.

        return
        # Encerra o tratamento desse erro.

    print("Erro no comando:", repr(erro))
    # Exibe detalhes de outros erros no terminal.

    await ctx.send(
        "❌ Ocorreu um erro ao executar esse comando."
    )
    # Envia uma mensagem genérica para o usuário.


# ============================================================
# 30. INICIALIZAÇÃO DO GAIA
# ============================================================

if not TOKEN:
    # Verifica se o token foi encontrado no arquivo .env.

    raise ValueError(
        "Token não encontrado! Configure DISCORD_TOKEN no arquivo .env."
    )
    # Interrompe o programa se o token não estiver configurado.



# Inicia o bot e conecta sua conta ao Discord utilizando o token.
# A partir daqui, o GAIA fica disponível para receber comandos.



TOKEN = "?"

bot.run("?")


