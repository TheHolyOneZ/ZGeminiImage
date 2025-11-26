# ZGeminiImage - Discord Bot Cog

## **ZGeminiImage** is a Discord bot cog that integrates Google's **Gemini 2.5 Flash Image** model to generate AI-powered images directly in your Discord server. The cog provides a comprehensive admin control panel, role-based permissions, style presets, image history tracking, and advanced API key management with load balancing and failover support.




> 💡 **Built for the Zygnal Ecosystem — to download and use this extension, you must be part of the Zygnal Ecosystem.**  
> This extension (cog) is part of the **Zygnal Ecosystem** and is only available through its supported platforms.  
> You can use it with:  
> - The **[Discord Bot Framework](https://github.com/TheHolyOneZ/discord-bot-framework)** — ideal for developers who want full control and flexibility *(includes an integrated extension marketplace)*, or  
> - The **[ZygnalBot](https://zygnalbot.de)** — a prebuilt, plug-and-play Discord bot *(also includes an integrated extension marketplace)*.  
>
> Browse and install extensions at [zygnalbot.com/extension](https://zygnalbot.com/extension).  
> For help or community discussions, join us on Discord: [discord.gg/sgZnXca5ts](https://discord.gg/sgZnXca5ts)






## License Notice
This software is released under a **Custom License Agreement** included at the top of the source file. Please review the license carefully before use. Key points include:
- Non-commercial use only through authorized distribution channels
- No modification of code or attribution
- No redistribution or resale permitted
- Powered by Google's Gemini AI - credit attribution required

---

## Overview
**ZGeminiImage** is a Discord bot cog that integrates Google's **Gemini 2.5 Flash Image** model to generate AI-powered images directly in your Discord server. The cog provides a comprehensive admin control panel, role-based permissions, style presets, image history tracking, and advanced API key management with load balancing and failover support.

---

## Core Features

### Image Generation
- **AI-Powered Generation**: Generate images from text prompts using Gemini 2.5 Flash Image
- **Style Presets**: Apply predefined artistic styles like Natural, Cyberpunk, Fantasy, Pastel, Anime, Oil Painting, Watercolor, and Sketch
- **Style Injection**: Styles are automatically appended to prompts as descriptive text for better results
- **Custom Styles**: Add, edit, and remove your own style presets with custom descriptions
- **Aspect Ratios**: Support for 1:1 (square), 16:9 (landscape), and 9:16 (portrait) formats
- **Automatic Aspect Detection**: Keywords like "landscape" or "portrait" in prompts auto-adjust aspect ratio
- **Negative Prompts**: Specify elements to avoid in generated images (appended with "Avoid:" prefix)
- **Re-Generation**: Modify and regenerate images with new prompts while preserving style settings
- **Download Button**: Download full-quality PNG images directly from Discord with ephemeral privacy
- **Image Gallery**: Browse, download, and manage your generated images with a built-in gallery viewer
- **Retry Logic**: Automatic retry with exponential backoff (3 attempts) for transient API failures
- **Error Handling**: Comprehensive error detection for blocked content, invalid keys, and short responses
- **Response Validation**: Checks for minimum image data length (1000 bytes) to detect API errors

### API Key Management
- **Encrypted Storage**: All API keys are encrypted using Fernet (AES-128-CBC) encryption with per-guild encryption keys
- **Main + Backup Keys**: Configure one main API key plus unlimited backup keys for redundancy
- **Multi-Key Addition**: Add multiple backup keys at once via comma-separated input
- **Load Balancing Mode**: Distribute API requests evenly across all configured keys (main + backups) with usage tracking
- **Failover Mode**: Automatically switch to backup keys if the main key fails
- **Key Toggle**: Switch between load balancing and failover modes with a single button
- **Connection Testing**: Test API connectivity to verify key validity with actual image generation test
- **Secure Key Storage**: Keys stored in per-guild `.env` files with separate `.key` files for encryption
- **Key Management Interface**: Paginated backup key browser showing last 5 characters of each key
- **Individual Key Removal**: Remove specific backup keys by index
- **Bulk Key Operations**: Clear all backup keys at once while preserving main key
- **API Key Validation**: Automatic format validation (must start with 'AIzaSy', minimum 39 characters)

### Permission System
- **Role-Based Access Control**: Configure which roles can use generate, edit, and optimize actions
- **Per-Action Permissions**: Grant or deny access to specific image operations per role
- **@everyone Support**: Configure default permissions for all server members
- **Role Browser**: Navigate through configured roles with a paginated interface
- **Live Editing**: Modify role configurations on-the-fly with modals

### Usage Limits & Quotas
- **Daily Image Limits**: Set per-action daily quotas (e.g., 100 generates per day)
- **File Size Limits**: Configure maximum file sizes for edit operations (in MB)
- **Per-Role Limits**: Customize limits for each role independently with max() inheritance
- **Usage Tracking**: Automatic daily usage tracking stored in per-guild `usage.json` files
- **30-Day Data Retention**: Usage data automatically cleaned up after 30 days
- **Cooldown System**: Configurable cooldowns per action (generate=5s, edit=3s, optimize=3s by default)
- **Real-Time Quota Display**: Shows "X/Y images used today" in every generation response
- **Limit Inheritance**: Multiple roles grant the highest (most permissive) limit available

### Default Settings
- **Configurable Defaults**: Set server-wide defaults for aspect ratio, style, output format, and max images per request
- **Quick Reset**: Reset all defaults to factory settings with one button (restores to natural/1:1/png/1)
- **Per-Guild Configuration**: Each server has independent default settings stored in `settings.json`
- **Future-Proof Design**: Settings prepared for future API capabilities (max_images, output_format)
- **Default Validation**: Aspect ratio validated against allowed values (1:1, 16:9, 9:16)

### Image History & Gallery
- **Persistent Storage**: Save up to 100 generated images per guild (automatically limited)
- **Metadata Tracking**: Records prompt, style, aspect ratio, timestamp, user ID, and unique UUID for each image
- **Gallery Viewer**: Browse your generated images with pagination controls (Previous/Next buttons)
- **Per-User Filtering**: Gallery only shows images generated by the viewing user
- **Delete Management**: Remove unwanted images from history (deletes both file and metadata)
- **Automatic Cleanup**: Old images (30+ days) are automatically purged to save storage via background task
- **Image File Storage**: PNG files stored in `history/` folder with UUID filenames
- **History Metadata**: Stored in `history.json` with first 100 characters of base64 data for thumbnails
- **Gallery Embeds**: Rich embeds showing prompt, style, aspect ratio, and date for each image
- **File Attachment Support**: Gallery displays full images as Discord attachments

---

## Commands

### `/zimage` - Generate Images
**Description**: Generate images using Gemini 2.5 Flash Image. Currently, only the `generate` action is fully supported.

**Parameters**:
- `action` (required): The action to perform - use **`generate`** (other actions like `edit`, `mask`, `optimize` are not yet implemented)
- `prompt` (required): Text description of the image to generate (max 2000 characters)
- `style` (optional): Artistic style preset to apply (autocomplete available)
- `attachment` (optional): Not currently used for generate action
- `negative_prompt` (optional): Elements to avoid in the generated image

**Usage Examples**:
```
/zimage action:generate prompt:A serene mountain landscape at sunset
/zimage action:generate prompt:Cyberpunk city street style:cyberpunk
/zimage action:generate prompt:Cute cat playing piano style:anime negative_prompt:dark colors, sad mood
```

**Response**:
- Displays an embed with the generated image
- Shows usage statistics (X/Y images used today)
- Includes action buttons: Download, Re-Generate

**Permissions Required**:
- User must have `generate` permission via role configuration
- Must not exceed daily usage limit
- Must respect cooldown period (default: 5 seconds)

**Notes**:
- Attempting to use `edit`, `mask`, or `optimize` actions will display a warning that these features are not yet implemented
- Prompts are automatically enhanced with style descriptions when a style is selected
- Landscape/portrait keywords in prompts may auto-adjust aspect ratio

---

### `/zgeminiimage-cfg` - Admin Control Panel
**Description**: Opens the comprehensive admin configuration panel for ZGeminiImage.

**Required Permission**: `Manage Server` (Administrator)

**Panel Tabs**:

#### 🔑 API Key Tab
- **Set Main Key**: Configure your primary Gemini API key (encrypted and stored securely)
- **Remove Main Key**: Delete the main API key
- **Add Backup Keys**: Add multiple backup API keys (comma-separated)
- **Manage Backups**: Browse, view, and remove individual backup keys
- **Toggle Mode**: Switch between Load Balancing and Failover modes
- **Test Connection**: Verify API connectivity with a test image generation

**Key Modes**:
- **⚖️ Load Balancing Mode**: Distributes requests evenly across all keys (main + backups) using round-robin selection
- **🛡️ Failover Mode**: Uses main key by default, only switches to backups on error

#### 🖼️ Defaults Tab
- **Edit Defaults**: Configure default aspect ratio, style, output format, and max images per request
- **Reset Defaults**: Restore all settings to factory defaults

**Configurable Settings**:
- Aspect Ratio: `1:1`, `16:9`, `9:16`
- Default Style: Any configured style preset
- Output Format: `png` or `jpeg`
- Max Images: Number per request (future-proofing)

#### 👥 Roles Tab
- **Add Role**: Create new role configuration with permissions and limits
- **Browse Roles**: Navigate through configured roles with pagination
- **Remove Role**: Delete a role configuration by ID

**Role Configuration**:
- **Permissions**: `generate`, `edit`, `optimize`
- **Limits**: Per-action daily quotas and file size limits
- **Format**: `action: daily=X, size=Y` (e.g., `generate: daily=100`)

**Browser Features**:
- Paginated navigation (◀️ / ▶️)
- Live editing of permissions and limits
- Delete individual roles
- View role IDs and Discord mentions

#### 🎨 Styles Tab
- **Add Style**: Create custom style presets with descriptions
- **Edit Style**: Modify existing style descriptions
- **Remove Style**: Delete style presets
- **View All**: Display complete library of available styles

**Built-in Styles**:
- **Natural**: Photorealistic natural style
- **Cyberpunk**: Futuristic neon cyberpunk aesthetic
- **Fantasy**: Epic fantasy art style
- **Pastel**: Soft pastel colors
- **Anime**: Japanese anime art style
- **Oil Painting**: Classic oil painting technique
- **Watercolor**: Soft watercolor wash effect
- **Sketch**: Hand-drawn pencil sketch

---

### `/zgallery` - Browse Image History
**Description**: Opens a paginated gallery viewer to browse your generated images.

**Features**:
- View images with full metadata (prompt, style, aspect ratio, date)
- Navigate with Previous/Next buttons (◀️ / ▶️)
- Delete images from history
- Shows "Image X of Y" counter

**Display Information**:
- Full prompt text
- Applied style preset
- Aspect ratio used
- Generation timestamp
- Image preview

**Notes**:
- Only shows images generated by the user running the command
- History limited to 100 most recent images per guild
- Images older than 30 days are automatically deleted

---

## Interactive Components

### Image Action Buttons
After generating an image, the following buttons appear:

#### 📥 Download
- Downloads the image as a PNG file
- Sends privately (ephemeral message)
- Preserves full quality
- Decodes base64 data and serves as Discord File attachment

#### ✏️ Re-Generate
- Opens a modal to modify the prompt
- Preserves original style setting
- Pre-fills modal with original prompt for easy editing
- Generates new image with updated prompt
- Counts toward daily usage limit
- Requires `generate` permission
- Shows updated usage counter in new embed
- Creates new ImageActionsView with fresh Download/Re-Generate buttons

### Admin Panel Navigation
All admin panel tabs include:
- Tab buttons for quick navigation (🔑 API Key, 🖼️ Defaults, 👥 Roles, 🎨 Styles)
- Context-specific action buttons per tab
- Real-time updates when settings change

### Role Browser Controls
When browsing roles:
- **◀️ Previous**: View previous role configuration
- **▶️ Next**: View next role configuration
- **✏️ Edit**: Modify current role's permissions and limits
- **🗑️ Delete**: Remove current role configuration
- **Close**: Exit browser

### Backup Key Manager
When managing backup keys:
- **⬅️ / ➡️**: Navigate pages (5 keys per page with pagination)
- **🧨 Remove Key**: Delete specific backup key by index number (0-based indexing)
- **🗑️ Clear All**: Remove all backup keys at once (keeps main key intact)
- **Close**: Exit manager
- **Key Display**: Shows last 5 characters of each key for identification
- **Index Numbers**: Displays 0-based index for each key in the list
- **Live Updates**: Automatically refreshes main panel after key operations
- **Error Handling**: Validates index bounds and file existence before removal

---

## Configuration Workflow

### Initial Setup
1. Run `/zgeminiimage-cfg` to open admin panel
2. Navigate to **🔑 API Key** tab
3. Click **Set Main Key** and paste your Gemini API key
4. (Optional) Click **Add Backup Keys** and paste additional keys (comma-separated)
5. Click **Test Connection** to verify setup

### Configuring Permissions
1. Open admin panel (`/zgeminiimage-cfg`)
2. Go to **👥 Roles** tab
3. Click **Add Role**
4. Enter Role ID (or `@everyone` for all members)
5. Enter permissions: `generate, edit, optimize`
6. (Optional) Enter limits: `generate: daily=100, size=10`
7. Submit modal

### Adding Custom Styles
1. Open admin panel
2. Go to **🎨 Styles** tab
3. Click **Add Style**
4. Enter style name (e.g., `vaporwave`)
5. Enter description (e.g., `in a retro 80s vaporwave aesthetic`)
6. Submit modal

### Editing Role Limits
1. Open admin panel
2. Go to **👥 Roles** tab
3. Click **Browse Roles**
4. Navigate to desired role
5. Click **✏️ Edit**
6. Modify permissions or limits
7. Submit modal

---

## Permission Format Reference

### Permissions Field
Comma-separated list of actions:
```
generate, edit, optimize
```

### Limits Field
One action per line, with optional parameters:
```
generate: daily=100
edit: daily=50, size=10
optimize: daily=30, size=5
```

**Parameters**:
- `daily`: Maximum images per day for this action
- `size`: Maximum file size in MB (for edit/optimize actions)

**Examples**:
```
generate: daily=200
edit: daily=100, size=20
optimize: daily=50
```

---

## Data Storage & Security

### Encryption
- All API keys encrypted with **Fernet (AES-128-CBC)** symmetric encryption
- Separate encryption key per guild stored in `encryption.key` files
- Keys decrypted only during API calls, never logged or persisted in memory
- Automatic key generation on first use if not present
- Base64-encoded Fernet keys for text file storage
- Failed decryption returns None instead of crashing (graceful error handling)

### File Structure
```
data/zgeminiimage/
├── <guild_id>/
│   ├── encryption.key          # Fernet encryption key
│   ├── api_keys.env            # Encrypted API keys
│   ├── settings.json           # Guild configuration
│   ├── usage.json              # Daily usage tracking
│   ├── history.json            # Image metadata
│   └── history/                # Generated image files
│       ├── <uuid>.png
│       ├── <uuid>.png
│       └── ...
```

### Automatic Cleanup
- **Usage Data**: Entries older than 30 days are automatically deleted on cog load
- **Image Files**: Images older than 30 days are purged from disk via background task (runs daily)
- **History Limit**: Maximum 100 images stored per guild (oldest removed when limit exceeded)
- **Background Task**: Cleanup task runs every 24 hours after bot startup
- **Error Recovery**: Cleanup errors don't crash the bot (1-hour retry on failure)

### Privacy
- Image history is per-user (only you see your generated images via user_id filtering)
- Gallery browser filters by user ID automatically
- Usage tracking is per-user, per-action, per-day (key format: `user_id:action:YYYY-MM-DD`)
- Download button sends ephemeral messages (only visible to requester)
- All admin panel operations are ephemeral for privacy

---

## Usage Limits & Cooldowns

### Default Limits
- **Daily Quota**: 50 images per action (if no role limit configured)
- **File Size**: 10 MB maximum (if no role limit configured)
- **Cooldowns**:
  - Generate: 5 seconds
  - Edit: 3 seconds
  - Optimize: 3 seconds

### Customization
All limits and cooldowns can be overridden via:
- Role-specific configurations in admin panel
- Settings stored in `settings.json`

### Limit Inheritance
- If a user has multiple roles, the **highest limit** applies
- `@everyone` role limits act as baseline
- More permissive role limits override restrictive ones

---

## API Key Modes Explained

### 🛡️ Failover Mode (Default)
- **Primary**: Uses main API key for all requests
- **Fallback**: Only switches to backup keys if main key fails (one failover attempt)
- **Key Selection**: Returns first backup key that isn't the failed key
- **Use Case**: When you have one primary key and backups for emergencies
- **Behavior**: No usage tracking, simple error-triggered failover

### ⚖️ Load Balancing Mode
- **Distribution**: Rotates through all keys (main + backups) evenly
- **Tracking**: Tracks usage count per key in `api_key_usage` dictionary (indexed 0, 1, 2...)
- **Selection**: Always picks the key with lowest usage count (min_usage algorithm)
- **Persistence**: Usage counts saved to `settings.json` after each request
- **Use Case**: When you want to distribute requests across multiple keys to avoid rate limits
- **Algorithm**: Iterates through all keys, finds minimum usage, increments counter

**Toggle Between Modes**:
- Open admin panel → **🔑 API Key** tab → Click **Toggle Mode**
- Current mode is displayed in the API Key panel embed

---

## Troubleshooting

### "API Key is not configured"
- Open `/zgeminiimage-cfg` → **🔑 API Key** tab
- Click **Set Main Key** and enter your Gemini API key
- Verify key format starts with `AIzaSy` and is at least 39 characters

### "You don't have permission for this action"
- Contact server admin to configure role permissions
- Admin: Use `/zgeminiimage-cfg` → **👥 Roles** tab → Add your role with desired permissions

### "Daily limit reached"
- You've exceeded your daily quota for this action
- Limits reset at midnight UTC
- Contact admin to increase your role's daily limit

### "Cooldown active"
- Wait the specified seconds before retrying
- Default cooldowns: generate=5s, edit=3s, optimize=3s
- Admin can adjust cooldowns in `settings.json`

### "Content blocked" or safety errors
- Your prompt was flagged by Gemini's safety system
- Try rephrasing your prompt to be less explicit
- Avoid sensitive topics (violence, adult content, etc.)

### Image generation fails silently
- Check that your API key is valid: Click **Test Connection** in admin panel
- Verify API key has Gemini API enabled in Google Cloud Console
- Check bot logs for detailed error messages

---

## Feature Notes

### Current Limitations
- **Edit/Mask/Optimize**: These actions are **not yet implemented** for Gemini 2.5 Flash Image
  - Attempting to use them shows a warning message
  - Only `generate` action is fully functional
  - Feature notice explains model limitations
- **Multi-Image Generation**: `max_images` setting exists but Gemini 2.5 Flash Image currently returns one image per request
- **Attachment Parameter**: Not currently used in generate action (reserved for future edit/mask features)
- **Output Format Override**: Gemini API may override format settings (noted in defaults panel)
- **Commented Code**: Old folder structure code commented out but preserved in source

### Future Enhancements
- Full edit/mask/optimize support when Gemini API adds these capabilities
- Multi-image generation in single request
- Additional output formats
- Advanced prompt engineering options

---

## Support & Attribution

**Created by**: TheHolyOneZ (TheZ)  
**Powered by**: Google Gemini AI  
**Official Site**: zygnalbot.com/extension/

**Footer Text**: All embeds display "Made by TheHolyOneZ • ZGeminiImage"

---

## Additional Features

### Hybrid Commands
- All commands support both prefix (`!command`) and slash (`/command`) invocation
- Automatic deferral for long-running operations to prevent timeout
- Interaction response handling for both command types (Context vs Interaction objects)
- Ephemeral response support for privacy-sensitive operations

### Autocomplete
- **Action Autocomplete**: Filters available actions based on user input (currently only "generate")
- **Style Autocomplete**: Dynamic style list based on guild settings with fuzzy matching (max 25 results)
- Style display names converted from snake_case to Title Case for better readability

### Logging
- Comprehensive logging via `discord.cog.ZGeminiImage` logger
- API key operations logged (set, remove, add backup)
- Image generation errors logged with full error messages
- Cleanup operations logged (files deleted, usage entries cleaned)
- Mode toggle operations logged (load balancing vs failover)
- Failed decryption attempts logged without exposing keys

### Error Messages
- User-friendly error messages for common issues (no API key, daily limit, cooldown, permissions)
- Detailed error context for debugging (includes prompt snippet in logs)
- Safety filter detection and reporting ("Content blocked" messages)
- Invalid key format validation with helpful hints
- Ephemeral error messages to avoid public embarrassment

### Admin Permissions
- `/zgeminiimage-cfg` requires `Manage Server` permission
- Role browser and editing restricted to admins
- API key management locked to server administrators
- Settings modification protected by permission checks

### Cog Lifecycle
- `cog_load`: Initializes aiohttp session, loads encryption keys, starts cleanup task
- `cog_unload`: Closes aiohttp session, cancels background tasks gracefully
- Automatic cleanup task runs every 24 hours (sleeps 86400 seconds)
- Error recovery in cleanup task (retries after 1 hour on failure)

### Settings Persistence
- All settings stored in per-guild JSON files with 2-space indentation
- Atomic file operations with asyncio locks to prevent corruption
- Default settings merged with loaded settings to handle version upgrades
- Settings automatically created on first access if missing

### Modal System
- All modals inherit from `BaseCogModal` for consistent panel updates
- Text input validation before saving (aspect ratio, role ID, style names)
- Pre-filled defaults in edit modals for easy modification
- Multi-line text support for limits and descriptions
- Error messages displayed ephemerally on validation failures

### Button System
- Dynamic button generation based on current admin panel tab
- Button state management (disabled when at pagination boundaries)
- Row-based layout for organized button placement (max 5 per row)
- Custom IDs for reliable callback routing
- Button style variations (primary, secondary, success, danger)

### Encryption Details
- **Algorithm**: Fernet (symmetric encryption using AES-128-CBC with PKCS7 padding)
- **Key Generation**: Unique per guild, randomly generated on first use via `Fernet.generate_key()`
- **Key Storage**: Separate `.key` files in guild folders (plain text base64-encoded Fernet keys)
- **Decryption**: Only occurs during API calls, never persisted in memory
- **Error Handling**: Returns None on decryption failure instead of raising exceptions
- **Preloading**: All guild encryption keys loaded into memory dictionary on cog startup

### Rate Limiting
- Cooldowns prevent spam and protect API quotas (stored in-memory dictionary)
- Usage tracking ensures fair distribution across users (per-day counters)
- Load balancing spreads requests across multiple keys to avoid individual key rate limits
- Cooldown tracking uses `guild_id:user_id:action` composite keys
- Elapsed time calculated via UTC timestamps with sub-second precision

### Image Quality
- Output format: PNG by default (configurable to JPEG)
- Aspect ratios automatically applied based on settings or prompt keywords
- Full-resolution images saved to history (not downscaled)
- Base64 encoding/decoding for storage and transmission
- Minimum data length validation (1000 bytes) to detect errors

### Gallery System
- Images stored as PNG files with UUID filenames (e.g., `abc-123-def.png`)
- Metadata tracked in `history.json` with full prompt, style, aspect ratio, timestamp, user ID
- Automatic pagination for easy browsing (Previous/Next with disabled buttons at bounds)
- Per-user filtering for privacy (only shows images where `user_id` matches)
- File attachment system for displaying images in embeds
- Delete operation removes both file and metadata entry simultaneously
- Circular navigation prevented by button disable logic

---

## Quick Reference

### Admin Commands
- `/zgeminiimage-cfg` - Open admin panel

### User Commands
- `/zimage action:generate prompt:<text>` - Generate image
- `/zimage action:generate prompt:<text> style:<style>` - Generate with style
- `/zimage action:generate prompt:<text> negative_prompt:<avoid>` - Generate with negative prompt
- `/zgallery` - Browse your images

### Key Shortcuts
- Main API key setup: Admin Panel → 🔑 API Key → Set Main Key
- Role permissions: Admin Panel → 👥 Roles → Add Role
- Custom styles: Admin Panel → 🎨 Styles → Add Style
- Test connection: Admin Panel → 🔑 API Key → Test Connection
