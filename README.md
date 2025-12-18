# 🏆 TBL Point Hunter Bot

A reply-based point transfer bot for Telegram groups.  
Built for simplicity, fairness, and community engagement.

---

## 🎯 Core Idea

This bot allows users to transfer points by replying with a **single numeric value** to another user’s message.

Examples:
- Reply `10` → give 10 points  
- Reply `-5` → deduct 5 points (admin only)

No commands. No APIs. No complexity.

---

## ✨ Features

- Reply-based point transfer system  
- Public user-to-user transfers  
- Admin override with positive & negative values  
- Balance check for normal users  
- Bot accounts cannot receive points  
- Transaction log sent to a channel  
- Per-user transfer history (last 5 records)  
- Works only in a specific group  

---

## 🔐 Rules & Logic

- Transfers work **only by replying** to a message  
- Message must contain **only a number**  
- Normal users:
  - Can send only positive values  
  - Must have sufficient balance  
- Admins:
  - Can add or deduct points  
- Self-transfer is blocked  

---

## 📢 Transaction Log

Every successful transfer is logged in a channel in this format:

@sender > @receiver : +10 💎 @admin > @user : -5 💎

---

## 🧾 History System

Command: /history

Shows the **last 5 transfers** for the user only.

---

## 🚫 Restrictions

- Bot works in **one predefined group only**
- Other groups are ignored silently
- No API, no database, no webhooks

---

## 🧪 Technical Info

- Platform: TeleBotHost 
- Storage: Bot properties  
- External APIs: None  
- Database: Not required  

---

## 🏆 Contest Note

This bot avoids commands and replaces them with natural interaction.  
The reply-based mechanic makes point transfers feel human and intuitive.

Simple idea. Clean execution. Unique behavior.

---

## 🔗 Bot Link

https://t.me/tblpointbot

