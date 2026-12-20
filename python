
import os
import discord
from discord import app_commands

TOKEN = os.getenv("DISCORD_TOKEN")

intents = discord.Intents.default()
client = discord.Client(intents=intents)
tree = app_commands.CommandTree(client)


@client.event
async def on_ready():
    await tree.sync()
    print(f"Snowstorm Alert NA conectado como {client.user}")


@tree.command(
    name="ping",
    description="Comprueba si Snowstorm Alert NA está funcionando"
)
async def ping(interaction: discord.Interaction):
    await interaction.response.send_message(
        "❄️ Snowstorm Alert NA está conectado correctamente!"
    )


@tree.command(
    name="estado",
    description="Consulta el estado del bot"
)
async def estado(interaction: discord.Interaction):
    await interaction.response.send_message(
        "❄️ Snowstorm Alert NA está activo.\n"
        "🌨️ Región configurada: NA\n"
        "⏳ Detector de tormentas: pendiente de conectar."
    )


if not TOKEN:
    raise RuntimeError("Falta la variable DISCORD_TOKEN")

client.run(TOKEN)
