import discord
from discord.ext import commands
import requests
import pyttsx3
from googletrans import Translator
import asyncio

# ==============================
# CONFIGURACAO DO BOT
# ==============================

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(
    command_prefix="!",
    intents=intents
)

# ==============================
# CONFIGURACAO DA VOZ
# ==============================

voz = pyttsx3.init()

voz_encontrada = False

for v in voz.getProperty("voices"):
    nome = v.name.lower()

    if "maria" in nome or "portuguese" in nome:
        voz.setProperty("voice", v.id)
        voz_encontrada = True

        print("Voz selecionada:", v.name)
        break

if not voz_encontrada:
    print("Aviso: voz em portugues nao encontrada.")

voz.setProperty("rate", 175)
voz.setProperty("volume", 1.0)


def falar(texto):
    try:
        voz.say(texto)
        voz.runAndWait()

    except Exception as erro:
        print("Erro na voz:", erro)


# ==============================
# BUSCAR E TRADUZIR CURIOSIDADE
# ==============================

def buscar_fato():

    url = "https://uselessfacts.jsph.pl/random.json"

    try:
        print("Buscando curiosidade...")

        resposta = requests.get(url, timeout=15)
        resposta.raise_for_status()

        dados = resposta.json()
        fato_ingles = dados["text"]

        print("Fato encontrado:", fato_ingles)
        print("Traduzindo para portugues...")

        try:
            tradutor = Translator()

            traducao = tradutor.translate(
                fato_ingles,
                src="en",
                dest="pt"
            )

            fato_portugues = traducao.text

            print("Traducao:", fato_portugues)

            return fato_portugues

        except Exception as erro:
            print("Erro na traducao:", repr(erro))

            return (
                "Nao consegui traduzir esta curiosidade. "
                "O texto original e: " + fato_ingles
            )

    except Exception as erro:
        print("Erro ao buscar curiosidade:", repr(erro))

        return "Nao foi possivel buscar uma curiosidade agora."


# ==============================
# COMANDO !START
# ==============================

@bot.command()
async def start(ctx):

    mensagem = (
        f"Ola, {ctx.author.name}! "
        "Seja bem-vindo ao meu bot de curiosidades!"
    )

    await ctx.send(mensagem)


# ==============================
# COMANDO !FACT
# ==============================

@bot.command()
async def fact(ctx):

    await ctx.send("Estou procurando uma curiosidade...")

    fato = await asyncio.to_thread(buscar_fato)

    await ctx.send("Curiosidade: " + fato)

    # Le a curiosidade no computador
    await asyncio.to_thread(falar, fato)


# ==============================
# EVENTO DE CONEXAO
# ==============================

@bot.event
async def on_ready():

    print("==============================")
    print("BOT CONECTADO COM SUCESSO!")
    print("Nome:", bot.user)
    print("==============================")
TOKEN = ""

bot.run('')

