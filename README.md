import discord
from discord.ext import commands

import tensorflow as tf
import numpy as np
from PIL import Image


def get_class(model_path, labels_path, image_path):

    # Carrega o modelo
    model = tf.keras.models.load_model(model_path)

    # Carrega os labels
    with open(labels_path, "r", encoding="utf-8") as file:
        labels = [line.strip() for line in file.readlines()]

    # Abre a imagem
    image = Image.open(image_path).convert("RGB")

    # Redimensiona para o tamanho esperado pelo modelo
    image = image.resize((224, 224))

    # Converte para array
    image_array = np.asarray(image)

    # Normaliza os pixels
    image_array = (image_array.astype(np.float32) / 127.5) - 1

    # Adiciona dimensão do batch
    image_array = np.expand_dims(image_array, axis=0)

    # Faz a previsão
    prediction = model.predict(image_array, verbose=0)

    # Pega a classe com maior probabilidade
    index = np.argmax(prediction)

    confidence = prediction[0][index]

    return f"{labels[index]} ({confidence * 100:.2f}%)"


# Configuração do Discord
intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='$', intents=intents)


@bot.event
async def on_ready():
    print(f'Bot conectado com sucesso como {bot.user}')


@bot.command()
async def check(ctx):

    if ctx.message.attachments:

        for attachment in ctx.message.attachments:

            file_name = attachment.filename

            # Salva a imagem
            await attachment.save(f"./{file_name}")

            # Classifica a imagem
            resultado = get_class(
                model_path="./keras_model.h5",
                labels_path="labels.txt",
                image_path=f"./{file_name}"
            )

            # Envia o resultado no Discord
            await ctx.send(resultado)

    else:
        await ctx.send("Você esqueceu de enviar a imagem :(")


# Coloque aqui o NOVO token do seu bot
bot.run("SEU_NOVO_TOKEN_AQUI")
