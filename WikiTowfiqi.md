# bot_main.py
import pywikibot
import time
from datetime import datetime

site = pywikibot.Site('wikitowfiqi', 'miraheze')
site.login()  # interactive বা cached credentials ব্যবহার করবে

def send_welcome(username):
    talk_title = f'User_talk:{username}'
    page = pywikibot.Page(site, talk_title)
    timestamp = datetime.utcnow().strftime('%Y-%m-%d %H:%M UTC')
    welcome = f"\n\n== Welcome ==\nHi [[User:{username}]]! Welcome to WiKiTowFiqi. This message was posted by Al TowFiqi Bot on {timestamp}.\n"
    page.text = page.text + welcome if page.exists() else welcome
    page.save(summary='Automated welcome message (Al TowFiqi Bot)')

def create_article(title, content):
    page = pywikibot.Page(site, title)
    if page.exists():
        print(f"{title} already exists, skipping.")
        return
    page.text = content
    page.save(summary='Automated article creation (Al TowFiqi Bot)')

if __name__ == '__main__':
    # Example: you would replace this with logic to fetch/generate names & content
    new_users = ['BotTestUser1']  # replace with actual usernames or generated list
    for u in new_users:
        try:
            send_welcome(u)
            # create a simple article for demonstration
            create_article(f'নিবন্ধ_{u}', f"'''নিবন্ধ: {u}'''\nThis article was auto-created by Al TowFiqi Bot.")
            time.sleep(2)  # be polite
        except Exception as e:
            print("Error for", u, e)