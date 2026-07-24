import discord
from discord import app_commands
import random
import os
from dotenv import load_dotenv
import asyncio

load_dotenv()
TOKEN = os.getenv('DISCORD_TOKEN')

intents = discord.Intents.default()
intents.message_content = True

class GamblingBot(discord.Client):
    def __init__(self):
        super().__init__(intents=intents)
        self.tree = app_commands.CommandTree(self)
        self.users = {}  # {user_id: コイン数}

    def get_balance(self, user_id):
        return self.users.get(user_id, 500)  # 初期500コイン

    def save_balance(self, user_id, amount):
        self.users[user_id] = amount

bot = GamblingBot()

@bot.tree.command(name="balance", description="所持金を確認するにゃ")
async def balance(interaction: discord.Interaction):
    uid = interaction.user.id
    bal = bot.get_balance(uid)
    await interaction.response.send_message(f"**{interaction.user.name}** の所持金: **{bal}** コイン ✨")

@bot.tree.command(name="daily", description="毎日コインをもらうにゃん")
async def daily(interaction: discord.Interaction):
    uid = interaction.user.id
    current = bot.get_balance(uid)
    reward = random.randint(100, 300)
    bot.save_balance(uid, current + reward)
    await interaction.response.send_message(f"**{interaction.user.name}** に **{reward}** コインあげるにゃん！\n現在の所持金: **{current + reward}** コイン")

@bot.tree.command(name="slot", description="スロットで遊ぶ (100コイン消費)")
async def slot(interaction: discord.Interaction):
    uid = interaction.user.id
    bal = bot.get_balance(uid)
    
    if bal < 100:
        return await interaction.response.send_message("コインが足りないにゃ…💦")
    
    bot.save_balance(uid, bal - 100)
    
    emojis = ["🍒", "🍋", "🍉", "⭐", "🦊", "🐱", "💎"]
    a, b, c = random.choices(emojis, k=3)
    
    await interaction.response.send_message(f"**スロット！**\n{a} | {b} | {c}\n\n")
    
    await asyncio.sleep(1.5)
    
    if a == b == c:
        win = 1000
        result = "大当たり！！！✨"
    elif a == b or b == c or a == c:
        win = 300
        result = "当たり！"
    else:
        win = 0
        result = "はずれにゃ…"
    
    if win > 0:
        bot.save_balance(uid, bot.get_balance(uid) + win)
        await interaction.followup.send(f"**{result}**\n**{win}** コインゲット！\n現在の所持金: **{bot.get_balance(uid)}** コイン")
    else:
        await interaction.followup.send(f"**{result}**\n現在の所持金: **{bot.get_balance(uid)}** コイン")

@bot.tree.command(name="coinflip", description="コイン投げ (50/50)")
async def coinflip(interaction: discord.Interaction, bet: int):
    uid = interaction.user.id
    bal = bot.get_balance(uid)
    
    if bet < 10 or bet > bal:
        return await interaction.response.send_message("10〜所持金までの金額を指定してにゃ！")
    
    if random.random() < 0.5:
        bot.save_balance(uid, bal + bet)
        await interaction.response.send_message(f"**おめでとう！** 表！\n**{bet}** コイン勝ち！\n所持金: **{bal + bet}**")
    else:
        bot.save_balance(uid, bal - bet)
        await interaction.response.send_message(f"残念…裏！\n**{bet}** コイン負け…\n所持金: **{bal - bet}**")

@bot.event
async def on_ready():
    await bot.tree.sync()
    print(f"{bot.user} が起動したにゃん！")

bot.run(TOKEN)
