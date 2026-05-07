# 📦 Discord.py — Components V2 Full Documentation

> A complete reference guide for building rich, modern Discord bot UIs using **Components V2** with `discord.py`.

---

## 📋 Table of Contents

1. [What is Components V2?](#what-is-components-v2)     
2. [Requirements & Setup](#requirements--setup)
3. [Core Concept — LayoutView](#core-concept--layoutview)
4. [Component Reference](#component-reference)
   - [Container](#container)
   - [TextDisplay](#textdisplay)
   - [Separator](#separator)
   - [Section](#section)
   - [Thumbnail](#thumbnail)
   - [MediaGallery](#mediagallery)
   - [ActionRow](#actionrow)
   - [Button](#button)
   - [Select (Dropdown)](#select-dropdown)
5. [Building Layouts](#building-layouts)
6. [Interaction Handling](#interaction-handling)
7. [Full Examples](#full-examples)
   - [Example 1: Avatar Command](#example-1-avatar-command)
   - [Example 2: Help Menu with Dropdown](#example-2-help-menu-with-dropdown)
   - [Example 3: User Info Card](#example-3-user-info-card)
   - [Example 4: Confirmation Prompt](#example-4-confirmation-prompt)
8. [Common Patterns & Tips](#common-patterns--tips)
9. [Known Limitations](#known-limitations)
10. [More Info](#more-info)

---

## What is Components V2?

**Components V2** is Discord's modern message component system for bots. It allows you to create visually rich, structured messages that behave like mini user interfaces.

This system is more flexible than classic embeds because it supports:

- layout containers
- interactive buttons and dropdowns
- image galleries
- text sections with accessories
- dynamic updates

In `discord.py`, Components V2 is built around `discord.ui.LayoutView` and the component classes inside `discord.ui`.

---

## Requirements & Setup

Install the latest `discord.py` version:

```bash
pip install discord.py
```

> ⚠️ Components V2 requires **discord.py 2.4+**. Use the latest stable release.

Minimum bot setup:

```python
import discord
from discord.ext import commands

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix="!", intents=intents)
```

Common imports for Components V2:

```python
import discord
from discord.ext import commands
from discord import ui
from discord.ui import (
    LayoutView,
    Container,
    Section,
    TextDisplay,
    Separator,
    MediaGallery,
    Thumbnail,
    ActionRow,
    Button,
    Select,
)
from discord import SelectOption
```

---

## Core Concept — LayoutView

`LayoutView` is the **root container** for every Components V2 message. All component layouts begin here.

```python
class MyView(ui.LayoutView):
    def __init__(self):
        super().__init__(timeout=120)  # timeout in seconds or None for no timeout
        container = ui.Container()
        container.add_item(ui.TextDisplay("Hello, world!"))
        self.add_item(container)
```

Send the view like this:

```python
await ctx.send(view=MyView())
```

### LayoutView Parameters

| Parameter | Type        | Description |
|-----------|-------------|-------------|
| `timeout` | `float|None` | Seconds before the view stops listening. Defaults to `180`. Use `None` for no timeout. |

### Useful Methods

- `self.clear_items()` — remove existing components
- `self.add_item(component)` — add a top-level component
- `await interaction.response.edit_message(view=self)` — update the message view

---

## Component Reference

### Container

A **Container** is a styled box that groups other components together. It is the primary layout block.

```python
container = ui.Container(
    *children,
    accent_color=None,
    spoiler=False,
    id=None,
)
```

**Two ways to add child components:**

```python
container = ui.Container(
    ui.TextDisplay("Line 1"),
    ui.TextDisplay("Line 2"),
)

container = ui.Container()
container.add_item(ui.TextDisplay("Line 1"))
container.add_item(ui.TextDisplay("Line 2"))
```

**Accent color:**

```python
container = ui.Container(
    ui.TextDisplay("This has a blue border!"),
    accent_color=discord.Color.blue()
)
```

**Spoiler container:**

```python
container = ui.Container(
    ui.TextDisplay("Hidden content!"),
    spoiler=True
)
```

---

### TextDisplay

`TextDisplay` renders **markdown text** inside a layout, including headings, lists, blockquotes, and code formatting.

```python
ui.TextDisplay("Your text here")
```

**Markdown examples:**

```python
ui.TextDisplay("# Big Heading")
ui.TextDisplay("**Bold** and *italic* and __underline__")
ui.TextDisplay("> Quote text")
ui.TextDisplay("`inline code`")
ui.TextDisplay("-# Small/subtext line")
```

**Dynamic content:**

```python
ui.TextDisplay(f"**User:** {member.name}")
ui.TextDisplay(f"**ID:** `{member.id}`")
ui.TextDisplay(f"**Joined:** <t:{int(member.joined_at.timestamp())}:R>")
```

---

### Separator

`Separator` adds a visual divider between components.

```python
ui.Separator(
    spacing=ui.SeparatorSpacing.small,
    visible=True,
)
```

**Example usage:**

```python
ui.Container(
    ui.TextDisplay("Section A"),
    ui.Separator(),
    ui.TextDisplay("Section B"),
    ui.Separator(visible=False),
    ui.TextDisplay("Section C"),
)
```

---

### Section

`Section` displays text on the left and an accessory (like a `Thumbnail`) on the right.

```python
ui.Section(
    *text_components,
    accessory=..., 
    id=None,
)
```

**Example:**

```python
section = ui.Section(
    ui.TextDisplay("### Welcome!"),
    ui.TextDisplay("Here's some info."),
    accessory=ui.Thumbnail(
        media=discord.UnfurledMediaItem(url="https://example.com/image.png"),
        description="Server logo",
    ),
)
```

> `Section` is ideal for profile cards, help boxes, and summary panels.

---

### Thumbnail

`Thumbnail` displays a small image inside a `Section`.

```python
ui.Thumbnail(
    media=discord.UnfurledMediaItem(url="https://..."),
    description="Alt text",
    spoiler=False,
)
```

**Avatar example:**

```python
ui.Thumbnail(
    media=discord.UnfurledMediaItem(url=member.display_avatar.url),
    description=f"{member.name}'s avatar"
)
```

> `Thumbnail` works only as a `Section` accessory.

---

### MediaGallery

`MediaGallery` displays image cards in a gallery layout.

```python
gallery = ui.MediaGallery()
gallery.add_item(
    media="https://example.com/image.png",
    description="Alt text",
    spoiler=False,
)
```

**Attachment example:**

```python
gallery = ui.MediaGallery()
gallery.add_item(media="attachment://avatar.png")
await ctx.send(view=view, files=[discord.File(image_bytes, filename="avatar.png")])
```

**Multiple images:**

```python
gallery = ui.MediaGallery()
gallery.add_item(media="https://example.com/image1.png")
gallery.add_item(media="https://example.com/image2.png")
```

> Up to **10 images** can be added to one `MediaGallery`.

---

### ActionRow

`ActionRow` groups buttons and selects horizontally.

```python
row = ui.ActionRow(
    ui.Button(label="Yes", style=discord.ButtonStyle.success),
    ui.Button(label="No", style=discord.ButtonStyle.danger),
)
```

> `ActionRow` can hold **up to 5 Buttons** OR **1 Select menu**, not both.

---

### Button

Buttons are the most common interactive component.

```python
ui.Button(
    label="Click Me",
    style=discord.ButtonStyle.primary,
    custom_id="my_button",
    url="https://...",
    emoji="✅",
    disabled=False,
    row=None,
)
```

**Styles:**

| Style | Purpose |
|-------|---------|
| `primary` | Main action |
| `secondary` | Secondary action |
| `success` | Confirm/positive |
| `danger` | Destructive/caution |
| `link` | External URL |

**Callback button:**

```python
btn = ui.Button(label="Confirm", style=discord.ButtonStyle.success, custom_id="confirm_btn")

async def on_confirm(interaction: discord.Interaction):
    await interaction.response.send_message("Confirmed!", ephemeral=True)

btn.callback = on_confirm
```

**Link button:**

```python
ui.Button(
    label="Visit Website",
    style=discord.ButtonStyle.link,
    url="https://discord.com",
)
```

---

### Select (Dropdown)

`Select` displays a dropdown menu for one or more values.

```python
ui.Select(
    placeholder="Choose an option...",
    min_values=1,
    max_values=1,
    options=[
        discord.SelectOption(label="Option A", value="a", description="First option", emoji="🔴"),
        discord.SelectOption(label="Option B", value="b", description="Second option", emoji="🟢"),
    ],
    custom_id="my_select",
    disabled=False,
)
```

**Options:**

| Parameter | Purpose |
|-----------|---------|
| `label` | Visible text |
| `value` | Internal value |
| `description` | Secondary text |
| `emoji` | Optional emoji |
| `default` | Pre-selected option |

**Callback handling:**

```python
self.dropdown = ui.Select(...)
self.dropdown.callback = self.on_select

async def on_select(self, interaction: discord.Interaction):
    selected = self.dropdown.values[0]
    await interaction.response.edit_message(...)
```

---

## Building Layouts

### Layout hierarchy

```
LayoutView
└── Container
    ├── TextDisplay
    ├── Separator
    ├── Section
    │   ├── TextDisplay
    │   └── Thumbnail
    ├── MediaGallery
    └── ActionRow
        ├── Button
        └── Button
```

### Nesting rules

| Parent | Allowed children |
|--------|------------------|
| `LayoutView` | `Container` only |
| `Container` | `TextDisplay`, `Separator`, `Section`, `MediaGallery`, `ActionRow` |
| `Section` | `TextDisplay` plus `Thumbnail` accessory |
| `ActionRow` | `Button` (max 5) or `Select` (1) |
| `MediaGallery` | image items via `.add_item()` |

> `Container` cannot contain another `Container`.

---

## Interaction Handling

### Restrict access to the command author

```python
class MyView(ui.LayoutView):
    def __init__(self, author: discord.Member):
        super().__init__(timeout=60)
        self.author = author

    async def interaction_check(self, interaction: discord.Interaction) -> bool:
        if interaction.user.id != self.author.id:
            await interaction.response.send_message("This isn't your menu!", ephemeral=True)
            return False
        return True
```

### Responding to interactions

```python
await interaction.response.send_message("Done!", ephemeral=True)
await interaction.response.edit_message(view=self)
await interaction.response.defer()
await interaction.followup.send("Finished!")
```

### Rebuilding the view dynamically

```python
async def on_button_click(self, interaction: discord.Interaction):
    self.clear_items()
    new_container = ui.Container(
        ui.TextDisplay("# Updated!"),
        ui.TextDisplay("The layout was rebuilt."),
    )
    self.add_item(new_container)
    await interaction.response.edit_message(view=self)
```

---

## Full Examples

### Example 1: Avatar Command

Displays a user's avatar in a gallery and provides download links.

```python
import discord
from discord.ext import commands
from discord import ui
from typing import Optional
import requests
from io import BytesIO


class Avatar(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="avatar", aliases=["av", "pfp"])
    @commands.cooldown(1, 5, commands.BucketType.user)
    async def avatar_command(self, ctx, member: Optional[discord.Member] = None):
        member = member or ctx.author
        avatar = member.display_avatar
        is_animated = avatar.is_animated()
        fmt = "gif" if is_animated else "png"
        filename = f"avatar.{fmt}"

        response = requests.get(avatar.replace(size=1024, format=fmt).url)
        avatar_data = BytesIO(response.content)

        class AvatarView(ui.LayoutView):
            def __init__(self):
                super().__init__()
                png_url = member.display_avatar.replace(size=1024, format="png").url
                jpg_url = member.display_avatar.replace(size=1024, format="jpg").url
                webp_url = member.display_avatar.replace(size=1024, format="webp").url

                gallery = ui.MediaGallery()
                gallery.add_item(media=f"attachment://{filename}")

                btn_png = ui.Button(label="PNG", style=discord.ButtonStyle.link, url=png_url)
                btn_jpg = ui.Button(label="JPG", style=discord.ButtonStyle.link, url=jpg_url)
                btn_webp = ui.Button(label="WEBP", style=discord.ButtonStyle.link, url=webp_url)
                button_row = ui.ActionRow(btn_png, btn_jpg, btn_webp)

                avatar_type = "Animated (GIF)" if is_animated else "Static"

                container = ui.Container(
                    ui.TextDisplay(f"# {member.name}'s Avatar"),
                    ui.Separator(),
                    ui.TextDisplay(f"**User:** {member.mention}"),
                    ui.TextDisplay(f"**ID:** `{member.id}`"),
                    ui.TextDisplay(f"**Type:** {avatar_type}"),
                    ui.TextDisplay("**Size:** 1024×1024"),
                    gallery,
                    ui.Separator(),
                    ui.TextDisplay("**Download formats:**"),
                    button_row,
                )
                self.add_item(container)

        await ctx.send(view=AvatarView(), files=[discord.File(avatar_data, filename=filename)])


async def setup(bot):
    await bot.add_cog(Avatar(bot))
```

---

### Example 2: Help Menu with Dropdown

Interactive category browser using `Select`.

```python
import discord
from discord.ext import commands
from discord import ui, SelectOption

COMMANDS = {
    "Moderation": ["`ban`", "`kick`", "`mute`", "`warn`", "`purge`"],
    "Utility": ["`avatar`", "`userinfo`", "`serverinfo`", "`ping`"],
    "Fun": ["`8ball`", "`meme`", "`joke`", "`rps`"],
    "Economy": ["`balance`", "`daily`", "`work`", "`shop`"],
}


class HelpView(ui.LayoutView):
    def __init__(self, bot: commands.Bot, author: discord.Member):
        super().__init__(timeout=120)
        self.bot = bot
        self.author = author
        self._build_home()

    def _build_home(self):
        self.clear_items()
        self.dropdown = ui.Select(
            placeholder="Select a category...",
            options=[
                SelectOption(label=cat, description=f"{len(cmds)} commands", value=cat)
                for cat, cmds in COMMANDS.items()
            ],
        )
        self.dropdown.callback = self.on_select

        section = ui.Section(
            ui.TextDisplay("### 🤖 Bot Help"),
            ui.TextDisplay("Use the dropdown below to browse commands by category."),
            accessory=ui.Thumbnail(
                media=discord.UnfurledMediaItem(url=self.bot.user.display_avatar.url),
                description="Bot avatar",
            ),
        )

        container = ui.Container(
            section,
            ui.Separator(),
            ui.TextDisplay(f"-# {len(COMMANDS)} categories available"),
            ui.ActionRow(self.dropdown),
        )
        self.add_item(container)

    async def interaction_check(self, interaction: discord.Interaction) -> bool:
        if interaction.user.id != self.author.id:
            await interaction.response.send_message("Run the `help` command yourself to use this menu.", ephemeral=True)
            return False
        return True

    async def on_select(self, interaction: discord.Interaction):
        category = self.dropdown.values[0]
        cmds = COMMANDS.get(category, [])
        self.clear_items()

        self.dropdown = ui.Select(
            placeholder="Select a category...",
            options=[
                SelectOption(label=cat, description=f"{len(c)} commands", value=cat, default=(cat == category))
                for cat, c in COMMANDS.items()
            ],
        )
        self.dropdown.callback = self.on_select

        section = ui.Section(
            ui.TextDisplay(f"### 📂 {category}"),
            ui.TextDisplay("  ".join(cmds)),
            accessory=ui.Thumbnail(
                media=discord.UnfurledMediaItem(url=self.bot.user.display_avatar.url),
                description=f"{category} icon",
            ),
        )

        container = ui.Container(
            section,
            ui.Separator(),
            ui.TextDisplay("-# Use the dropdown to switch categories."),
            ui.ActionRow(self.dropdown),
        )
        self.add_item(container)
        await interaction.response.edit_message(view=self)


class HelpCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="help")
    async def help_command(self, ctx):
        await ctx.send(view=HelpView(self.bot, ctx.author))


async def setup(bot):
    await bot.add_cog(HelpCog(bot))
```

---

### Example 3: User Info Card

A profile card that uses `Section` and `Thumbnail`.

```python
import discord
from discord.ext import commands
from discord import ui
from typing import Optional


class UserInfo(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="userinfo", aliases=["ui", "whois"])
    async def userinfo(self, ctx, member: Optional[discord.Member] = None):
        member = member or ctx.author

        joined = f"<t:{int(member.joined_at.timestamp())}:R>"
        created = f"<t:{int(member.created_at.timestamp())}:R>"
        roles = [r.mention for r in member.roles if r.name != "@everyone"]
        top_role = member.top_role.mention if member.top_role.name != "@everyone" else "None"
        status = str(member.status).capitalize()

        class UserInfoView(ui.LayoutView):
            def __init__(self):
                super().__init__()

                section = ui.Section(
                    ui.TextDisplay(f"# {member.display_name}"),
                    ui.TextDisplay(f"**Username:** {member.name}"),
                    ui.TextDisplay(f"**ID:** `{member.id}`"),
                    ui.TextDisplay(f"**Status:** {status}"),
                    accessory=ui.Thumbnail(
                        media=discord.UnfurledMediaItem(url=member.display_avatar.url),
                        description=f"{member.name}'s avatar",
                    ),
                )

                container = ui.Container(
                    section,
                    ui.Separator(),
                    ui.TextDisplay(f"**Joined Server:** {joined}"),
                    ui.TextDisplay(f"**Account Created:** {created}"),
                    ui.TextDisplay(f"**Top Role:** {top_role}"),
                    ui.TextDisplay(
                        f"**Roles ({len(roles)}):** {', '.join(roles[:5]) or 'None'}"
                        + (" ..." if len(roles) > 5 else ""),
                    ),
                    accent_color=member.color if member.color.value else discord.Color.blurple(),
                )
                self.add_item(container)

        await ctx.send(view=UserInfoView())


async def setup(bot):
    await bot.add_cog(UserInfo(bot))
```

---

### Example 4: Confirmation Prompt

A yes/no prompt with a dynamic response layout.

```python
import discord
from discord.ext import commands
from discord import ui


class ConfirmView(ui.LayoutView):
    def __init__(self, author: discord.Member, action: str):
        super().__init__(timeout=30)
        self.author = author
        self.action = action
        self._build_prompt()

    def _build_prompt(self):
        self.clear_items()

        btn_yes = ui.Button(label="✅ Confirm", style=discord.ButtonStyle.success, custom_id="yes")
        btn_no = ui.Button(label="❌ Cancel", style=discord.ButtonStyle.danger, custom_id="no")

        btn_yes.callback = self.on_confirm
        btn_no.callback = self.on_cancel

        container = ui.Container(
            ui.TextDisplay("## ⚠️ Are you sure?"),
            ui.Separator(),
            ui.TextDisplay(f"You are about to: **{self.action}**"),
            ui.TextDisplay("-# This action cannot be undone."),
            ui.Separator(),
            ui.ActionRow(btn_yes, btn_no),
            accent_color=discord.Color.yellow(),
        )
        self.add_item(container)

    async def interaction_check(self, interaction: discord.Interaction) -> bool:
        if interaction.user.id != self.author.id:
            await interaction.response.send_message("Not your prompt!", ephemeral=True)
            return False
        return True

    async def on_confirm(self, interaction: discord.Interaction):
        self.clear_items()
        container = ui.Container(
            ui.TextDisplay("## ✅ Confirmed!"),
            ui.TextDisplay(f"Action executed: **{self.action}**"),
            accent_color=discord.Color.green(),
        )
        self.add_item(container)
        await interaction.response.edit_message(view=self)

    async def on_cancel(self, interaction: discord.Interaction):
        self.clear_items()
        container = ui.Container(
            ui.TextDisplay("## ❌ Cancelled"),
            ui.TextDisplay("No changes were made."),
            accent_color=discord.Color.red(),
        )
        self.add_item(container)
        await interaction.response.edit_message(view=self)


class ModerationCog(commands.Cog):
    def __init__(self, bot):
        self.bot = bot

    @commands.command(name="nuke")
    @commands.has_permissions(administrator=True)
    async def nuke(self, ctx):
        view = ConfirmView(ctx.author, f"Nuke #{ctx.channel.name}")
        await ctx.send(view=view)


async def setup(bot):
    await bot.add_cog(ModerationCog(bot))
```

---

## Common Patterns & Tips

### Always rebuild interactive components when editing

If you call `self.clear_items()` and rebuild your view, make sure you recreate all interactive components and reassign callbacks.

```python
self.dropdown = ui.Select(placeholder="...", options=[...])
self.dropdown.callback = self.on_select
```

### Use attachment:// for local images

```python
gallery = ui.MediaGallery()
gallery.add_item(media="attachment://image.png")
await ctx.send(view=view, files=[discord.File(BytesIO(data), filename="image.png")])
```

### Accent colors help separate sections

```python
ui.Container(..., accent_color=discord.Color.from_rgb(255, 100, 0))
```

### Use timestamps for dynamic dates

```python
import datetime

ts = int(datetime.datetime.utcnow().timestamp())
ui.TextDisplay(f"<t:{ts}:F>")
```

### Ephemeral responses for private feedback

Use `ephemeral=True` for permission warnings, confirmations, and errors.

### Disable buttons after they are used

```python
btn = ui.Button(label="Done", style=discord.ButtonStyle.secondary, disabled=True)
```

---

## Known Limitations

| Limitation | Details |
|------------|---------|
| No nested Containers | `Container` cannot contain another `Container` |
| Thumbnail only in Section | `Thumbnail` only works as a `Section` accessory |
| ActionRow limit | Max 5 Buttons or 1 Select per row |
| MediaGallery limit | Up to 10 images per gallery |
| No embeds mixed | Components V2 messages cannot mix with classic embeds in the same send |
| LayoutView children | `LayoutView` accepts `Container` only |
| Select restrictions | A `Select` must be the only item in its `ActionRow` |

---

## More Info

### Useful resources

- Discord.py docs: https://docs.pycord.dev or the current official Discord.py documentation
- Discord components docs: https://discord.com/developers/docs/interactions/message-components
- Discord developer support: https://support.discord.com/hc/en-us/articles/1500001592442

### Compatibility notes

- Components V2 requires Discord client support; older clients may render layouts differently.
- `LayoutView` is different from classic `discord.ui.View`; use `LayoutView` for Components V2.
- If you need embed-like content, use separate messages instead of mixing embeds with Components V2.

### Debugging tips

- Print `interaction.data` to inspect selected values and button payloads.
- If interactions stop working after editing, ensure the new view still contains active buttons/selects.
- Keep `custom_id` values stable for callback-driven buttons.

### Best practices

- Keep layouts concise and readable.
- Avoid too many nested components.
- Use ephemeral responses for temporary feedback.
- Reuse helper methods for repeated view patterns.

### Contact

- Website: https://fyloai.web.app
- Creator: Mahinul Islam
- Find more contact and support links on the website.

> 📝 Tip: Test layouts in a development server first. Discord rendering may vary across desktop, mobile, and web clients.

---

*Made with ❤️ By Mahinul Islam of [FyloAI](https://fyloai.web.app) for discord.py bot developers*
