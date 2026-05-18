# Clean Telegram Bot with Telethon

## Objective

Build a professional Telegram bot using Telethon (MTProto client) with strict UI/UX standards. The bot must be clean, efficient, and provide a polished user experience without visual clutter.

---

## Absolute UI Rules (NON-NEGOTIABLE)

### 1. ZERO EMOJI POLICY
**NEVER use emojis anywhere in the bot interface.**
- No emojis in messages
- No emojis in button labels
- No emojis in descriptions or notifications
- Use clear, professional text only

### 2. INLINE BUTTONS ONLY FOR NAVIGATION
**All navigation must use inline keyboards.**
- Never rely on text commands for primary navigation
- Buttons must be logically organized
- Use numeric buttons for selections (1, 2, 3) not emojis
- Maximum 3 buttons per row for readability

### 3. AUTO-DELETE MESSAGES
**Implement automatic message cleanup to prevent chat clutter.**
- Delete previous bot messages when sending new ones
- Keep only the current interaction visible
- Clean up after user completes an action

### 4. LOADING ANIMATIONS ONLY (NO GHOST MESSAGES)
**When processing takes time, show rotating loading animation.**
- Use spinning animation: ⠋⠙⠹⠸⠼⠴⠦⠧⠇⠏
- **NEVER** use static "processing..." text that stays visible
- Delete loading message immediately after completion
- **FORBIDDEN**: Ghost messages like "Please wait...", "Processing your request..."

### 5. NUMERIC PRECISION
**Display numbers cleanly without decorative elements.**
- Format: `1,234.56` not `💰 1,234.56`
- Use proper thousand separators
- Consistent decimal places

---

## Technology Stack

- **Framework**: Telethon v1.34+
- **Database**: PostgreSQL with asyncpg
- **Cache**: Redis for session management
- **Queue**: Celery for background tasks
- **Logging**: structlog for structured logging

---

## Project Structure

```
telegram-bot/
├── bot/
│   ├── __init__.py
│   ├── client.py
│   ├── handlers/
│   │   ├── __init__.py
│   │   ├── start.py
│   │   ├── menu.py
│   │   └── user.py
│   ├── keyboards/
│   │   ├── __init__.py
│   │   └── inline.py
│   ├── middleware/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   └── logging.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── user_service.py
│   ├── repository/
│   │   ├── __init__.py
│   │   └── user_repository.py
│   └── utils/
│       ├── __init__.py
│       ├── message_manager.py
│       └── loading.py
├── config/
│   └── settings.py
├── migrations/
├── requirements.txt
└── main.py
```

---

## Client Setup

```python
# bot/client.py
from telethon import TelegramClient, events
from telethon.sessions import StringSession
import logging

logger = logging.getLogger(__name__)

class BotClient:
    def __init__(self, api_id: int, api_hash: str, bot_token: str):
        self.client = TelegramClient(
            StringSession(),
            api_id,
            api_hash
        )
        self.bot_token = bot_token
    
    async def start(self):
        """Start the bot client"""
        await self.client.start(bot_token=self.bot_token)
        logger.info("Bot started successfully")
        
        me = await self.client.get_me()
        logger.info(f"Bot username: @{me.username}")
    
    async def stop(self):
        """Stop the bot client"""
        await self.client.disconnect()
        logger.info("Bot stopped")
    
    def run(self):
        """Run the bot until disconnected"""
        self.client.run_until_disconnected()
```

---

## Message Manager (Auto-Delete)

```python
# bot/utils/message_manager.py
from telethon import TelegramClient
from telethon.tl.custom import Message
from typing import Dict, Optional
import asyncio

class MessageManager:
    """Manages message lifecycle with auto-delete functionality"""
    
    def __init__(self, client: TelegramClient):
        self.client = client
        self.user_messages: Dict[int, int] = {}  # user_id -> message_id
    
    async def send_and_cleanup(
        self,
        chat_id: int,
        text: str,
        buttons=None,
        parse_mode: str = 'html'
    ) -> Message:
        """Send message and delete previous bot message"""
        
        # Delete previous message if exists
        if chat_id in self.user_messages:
            try:
                await self.client.delete_messages(
                    chat_id,
                    self.user_messages[chat_id]
                )
            except Exception as e:
                # Message might be already deleted
                pass
        
        # Send new message
        message = await self.client.send_message(
            chat_id,
            text,
            buttons=buttons,
            parse_mode=parse_mode
        )
        
        # Store message ID for future cleanup
        self.user_messages[chat_id] = message.id
        
        return message
    
    async def edit_message(
        self,
        chat_id: int,
        message_id: int,
        text: str,
        buttons=None
    ):
        """Edit existing message"""
        await self.client.edit_message(
            chat_id,
            message_id,
            text,
            buttons=buttons
        )
    
    async def delete_message(self, chat_id: int, message_id: int):
        """Delete specific message"""
        try:
            await self.client.delete_messages(chat_id, message_id)
        except Exception:
            pass
```

---

## Loading Animation

```python
# bot/utils/loading.py
import asyncio
from telethon import TelegramClient
from typing import Callable, Any

LOADING_FRAMES = ["⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"]

class LoadingAnimation:
    """Display rotating loading animation during async operations"""
    
    def __init__(self, client: TelegramClient):
        self.client = client
    
    async def show_loading(
        self,
        chat_id: int,
        task_coroutine: Callable,
        loading_text: str = "Processing"
    ) -> Any:
        """
        Show loading animation while task executes.
        
        CRITICAL: This replaces ghost messages like "Please wait..."
        The animation is deleted immediately after task completion.
        """
        
        # Send initial loading message
        loading_msg = await self.client.send_message(
            chat_id,
            f"{LOADING_FRAMES[0]} {loading_text}"
        )
        
        # Create animation task
        animation_task = asyncio.create_task(
            self._animate(chat_id, loading_msg.id, loading_text)
        )
        
        try:
            # Execute the actual task
            result = await task_coroutine
        finally:
            # Stop animation and delete loading message
            animation_task.cancel()
            try:
                await animation_task
            except asyncio.CancelledError:
                pass
            
            await self.client.delete_messages(chat_id, loading_msg.id)
        
        return result
    
    async def _animate(self, chat_id: int, message_id: int, text: str):
        """Animate loading spinner"""
        frame_index = 0
        
        while True:
            try:
                await asyncio.sleep(0.1)
                frame_index = (frame_index + 1) % len(LOADING_FRAMES)
                
                await self.client.edit_message(
                    chat_id,
                    message_id,
                    f"{LOADING_FRAMES[frame_index]} {text}"
                )
            except asyncio.CancelledError:
                break
            except Exception:
                # Message might be deleted
                break
```

---

## Inline Keyboards

```python
# bot/keyboards/inline.py
from telethon import Button
from typing import List

class InlineKeyboards:
    """Factory for creating clean inline keyboards"""
    
    @staticmethod
    def main_menu() -> List[List[Button]]:
        """Main menu with clean button layout"""
        return [
            [
                Button.inline("View Profile", b"profile"),
                Button.inline("Settings", b"settings")
            ],
            [
                Button.inline("Transactions", b"transactions"),
                Button.inline("Reports", b"reports")
            ],
            [
                Button.inline("Help", b"help")
            ]
        ]
    
    @staticmethod
    def numeric_selection(options: List[str], prefix: str) -> List[List[Button]]:
        """
        Create numeric selection keyboard.
        
        CRITICAL: Use numbers (1, 2, 3) not emojis for selection.
        """
        buttons = []
        
        for i, option in enumerate(options, 1):
            buttons.append([
                Button.inline(f"{i}. {option}", f"{prefix}:{i}".encode())
            ])
        
        buttons.append([Button.inline("Back", b"back")])
        
        return buttons
    
    @staticmethod
    def confirmation(action: str) -> List[List[Button]]:
        """Confirmation keyboard"""
        return [
            [
                Button.inline("Confirm", f"confirm:{action}".encode()),
                Button.inline("Cancel", b"cancel")
            ]
        ]
    
    @staticmethod
    def pagination(
        current_page: int,
        total_pages: int,
        callback_prefix: str
    ) -> List[List[Button]]:
        """Pagination keyboard"""
        buttons = []
        
        nav_buttons = []
        
        if current_page > 1:
            nav_buttons.append(
                Button.inline("Previous", f"{callback_prefix}:{current_page-1}".encode())
            )
        
        nav_buttons.append(
            Button.inline(f"Page {current_page}/{total_pages}", b"noop")
        )
        
        if current_page < total_pages:
            nav_buttons.append(
                Button.inline("Next", f"{callback_prefix}:{current_page+1}".encode())
            )
        
        buttons.append(nav_buttons)
        buttons.append([Button.inline("Back to Menu", b"menu")])
        
        return buttons
```

---

## Handler Example

```python
# bot/handlers/start.py
from telethon import events
from bot.utils.message_manager import MessageManager
from bot.utils.loading import LoadingAnimation
from bot.keyboards.inline import InlineKeyboards

class StartHandler:
    def __init__(self, client, message_manager: MessageManager):
        self.client = client
        self.message_manager = message_manager
        self.loading = LoadingAnimation(client)
    
    async def handle_start(self, event: events.NewMessage.Event):
        """Handle /start command"""
        user = await event.get_sender()
        
        # Clean message without emojis
        welcome_text = f"""
<b>Welcome, {user.first_name}</b>

Account Management System

Select an option below to continue.
"""
        
        await self.message_manager.send_and_cleanup(
            event.chat_id,
            welcome_text,
            buttons=InlineKeyboards.main_menu()
        )
    
    async def handle_profile(self, event: events.CallbackQuery.Event):
        """Handle profile button"""
        
        # Show loading animation while fetching data
        async def fetch_profile():
            # Simulate API call
            await asyncio.sleep(2)
            return {
                'name': 'John Doe',
                'email': 'john@example.com',
                'balance': 1234.56,
                'member_since': '2024-01-15'
            }
        
        profile = await self.loading.show_loading(
            event.chat_id,
            fetch_profile(),
            "Loading profile"
        )
        
        # Format profile data cleanly (NO EMOJIS)
        profile_text = f"""
<b>Profile Information</b>

Name: {profile['name']}
Email: {profile['email']}
Balance: {profile['balance']:,.2f} USD
Member Since: {profile['member_since']}
"""
        
        await self.message_manager.send_and_cleanup(
            event.chat_id,
            profile_text,
            buttons=[[Button.inline("Back to Menu", b"menu")]]
        )
        
        await event.answer()  # Close loading indicator
```

---

## Data Formatting

```python
# bot/utils/formatters.py

def format_currency(amount: float, currency: str = "USD") -> str:
    """Format currency without emoji symbols"""
    return f"{amount:,.2f} {currency}"

def format_percentage(value: float) -> str:
    """Format percentage cleanly"""
    return f"{value:.2f}%"

def format_table(headers: List[str], rows: List[List[str]]) -> str:
    """Format data as aligned table"""
    lines = ["<pre>"]
    
    # Header
    lines.append(" | ".join(headers))
    lines.append("-" * (sum(len(h) for h in headers) + len(headers) * 3))
    
    # Rows
    for row in rows:
        lines.append(" | ".join(row))
    
    lines.append("</pre>")
    
    return "\n".join(lines)

def format_list(items: List[str], numbered: bool = True) -> str:
    """Format list cleanly"""
    if numbered:
        return "\n".join(f"{i}. {item}" for i, item in enumerate(items, 1))
    else:
        return "\n".join(f"- {item}" for item in items)
```

---

## State Management

```python
# bot/utils/state_manager.py
from enum import Enum
from typing import Dict, Any, Optional
import redis.asyncio as redis

class BotState(Enum):
    MAIN_MENU = "main_menu"
    PROFILE = "profile"
    SETTINGS = "settings"
    TRANSACTION_LIST = "transaction_list"
    AWAITING_INPUT = "awaiting_input"

class StateManager:
    """Manage user state with Redis"""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    async def set_state(
        self,
        user_id: int,
        state: BotState,
        data: Optional[Dict[str, Any]] = None
    ):
        """Set user state with optional data"""
        key = f"user:{user_id}:state"
        
        state_data = {
            'state': state.value,
            'data': data or {}
        }
        
        await self.redis.setex(
            key,
            3600,  # 1 hour TTL
            json.dumps(state_data)
        )
    
    async def get_state(self, user_id: int) -> tuple[BotState, Dict[str, Any]]:
        """Get user state and data"""
        key = f"user:{user_id}:state"
        
        data = await self.redis.get(key)
        
        if not data:
            return BotState.MAIN_MENU, {}
        
        state_data = json.loads(data)
        
        return (
            BotState(state_data['state']),
            state_data.get('data', {})
        )
    
    async def clear_state(self, user_id: int):
        """Clear user state"""
        key = f"user:{user_id}:state"
        await self.redis.delete(key)
```

---

## Error Handling

```python
# bot/utils/error_handler.py
from telethon import TelegramClient
from telethon.errors import (
    FloodWaitError,
    MessageNotModifiedError,
    MessageDeleteForbiddenError
)
import logging

logger = logging.getLogger(__name__)

class ErrorHandler:
    """Handle Telegram API errors gracefully"""
    
    @staticmethod
    async def handle_error(client: TelegramClient, chat_id: int, error: Exception):
        """Send user-friendly error message"""
        
        if isinstance(error, FloodWaitError):
            message = f"Rate limit exceeded. Please wait {error.seconds} seconds."
        elif isinstance(error, MessageNotModifiedError):
            # Ignore - message content is the same
            return
        elif isinstance(error, MessageDeleteForbiddenError):
            # Ignore - message already deleted
            return
        else:
            message = "An error occurred. Please try again later."
            logger.error(f"Unhandled error: {error}", exc_info=True)
        
        try:
            await client.send_message(
                chat_id,
                f"<b>Error</b>\n\n{message}",
                parse_mode='html'
            )
        except Exception as e:
            logger.error(f"Failed to send error message: {e}")
```

---

## Critical Rules

- **NEVER use emojis**: Anywhere in the bot interface
- **ALWAYS use inline keyboards**: For all navigation
- **ALWAYS auto-delete messages**: Keep chat clean
- **ALWAYS use loading animations**: Never static "processing" text
- **NEVER leave ghost messages**: Delete loading messages immediately
- **ALWAYS format numbers cleanly**: No decorative symbols
- **ALWAYS validate user input**: Before processing
- **ALWAYS handle errors gracefully**: User-friendly messages
- **ALWAYS use structured logging**: For debugging
- **ALWAYS implement rate limiting**: Prevent abuse

---

## Expected Deliverables

1. Telethon-based bot with clean UI
2. Message manager with auto-delete
3. Loading animation implementation
4. Inline keyboard factory
5. State management with Redis
6. Error handling middleware
7. Data formatting utilities
8. Database integration
9. Comprehensive logging
10. Deployment guide

---

## Success Criteria

- Zero emojis in entire bot interface
- All navigation uses inline keyboards
- Messages auto-delete correctly
- Loading animations work smoothly
- No ghost messages remain after operations
- Numbers formatted consistently
- Error handling covers all edge cases
- State management persists correctly
- Bot handles 1000+ concurrent users
- Response time under 500ms
