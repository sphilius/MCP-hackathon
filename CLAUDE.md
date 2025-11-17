# CLAUDE.md - AI Assistant Guide for MCP-Hackathon

**Version**: 1.0
**Last Updated**: November 17, 2025
**Purpose**: Guide for AI assistants (Claude, GPT, etc.) working with this codebase

---

## Project Overview

This is an **RSS Feed Reader** built using the **Model Context Protocol (MCP)** for the Gradio Agents & MCP Hackathon 2025. The system consists of two independent services that communicate via MCP:

1. **rss-mcp-server**: MCP server exposing RSS feed discovery and parsing tools
2. **rss-mcp-client**: Agentic chatbot using Claude Haiku to interact with the server

**Key Insight**: This is a **meta-repository** using git submodules. The actual application code lives in the submodule directories.

---

## Repository Structure

### Directory Layout

```
MCP-hackathon/                  # Meta repository (you are here)
├── README.md                   # User-facing project documentation
├── UPDATES.md                  # Detailed status report (read this!)
├── CLAUDE.md                   # This file - AI assistant guide
├── LICENSE                     # Apache 2.0
├── .gitmodules                 # Git submodule configuration
├── assets/
│   └── engineering_diagram.jpg # System architecture
│
├── rss-mcp-server/            # Git submodule - Server component
│   ├── rss_server.py          # Main Gradio app entry point
│   ├── requirements.txt       # Python dependencies
│   ├── functions/             # Core business logic
│   │   ├── tools.py           # MCP tool definitions (get_feed)
│   │   ├── feed_extraction.py # RSS discovery and parsing
│   │   └── summarization.py   # AI-powered content summarization
│   ├── assets/
│   │   └── html.py            # UI HTML templates
│   └── .github/
│       └── workflows/
│           └── publish_hf_space.yml  # HuggingFace deployment
│
└── rss-mcp-client/            # Git submodule - Client component
    ├── rss_client.py          # Main Gradio chatbot app
    ├── requirements.txt       # Python dependencies
    ├── client/                # MCP client implementation
    │   ├── mcp_client.py      # MCP protocol client wrapper
    │   ├── anthropic_bridge.py # Claude API integration
    │   └── interface.py       # Chat UI and flow control
    └── .github/
        └── workflows/
            └── publish_hf_space.yml  # HuggingFace deployment
```

### Important Files by Function

**Entry Points**:
- `rss-mcp-server/rss_server.py` - Server application
- `rss-mcp-client/rss_client.py` - Client application

**Core Logic**:
- `rss-mcp-server/functions/tools.py` - MCP tool implementation
- `rss-mcp-server/functions/feed_extraction.py` - RSS processing
- `rss-mcp-client/client/mcp_client.py` - MCP client implementation
- `rss-mcp-client/client/anthropic_bridge.py` - LLM integration

**Configuration**:
- `.gitmodules` - Submodule definitions
- `*/requirements.txt` - Python dependencies (keep synchronized!)

---

## Technology Stack

### Core Frameworks
- **Gradio 5.32.1**: Web UI framework with built-in MCP support
- **MCP (Model Context Protocol)**: Tool communication protocol
- **Python 3.10+**: Programming language

### AI/ML Services
- **Anthropic Claude Haiku 3**: Client-side LLM for orchestration
- **Meta Llama 3.1 8B**: Server-side summarization (via Modal)
- **Modal**: Serverless GPU inference platform

### Libraries
- **feedparser**: RSS/Atom feed parsing
- **findfeed**: RSS feed auto-discovery
- **boilerpy3**: Article text extraction from HTML
- **googlesearch-python**: Fallback website discovery
- **anthropic**: Official Anthropic Python SDK
- **openai**: OpenAI-compatible client (for Modal)

### Infrastructure
- **HuggingFace Spaces**: Deployment platform (Gradio SDK)
- **GitHub Actions**: CI/CD pipeline
- **Git Submodules**: Component isolation

---

## Code Architecture

### Server Component (rss-mcp-server)

**Flow**: `User Request → Gradio UI → get_feed() → RSS Discovery → Content Extraction → Summarization → JSON Response`

#### Key Classes and Functions

**`rss_server.py`**:
```python
# Main Gradio app with MCP server enabled
demo.launch(mcp_server=True)  # This exposes MCP endpoint at /gradio_api/mcp/sse
```

**`functions/tools.py`**:
```python
def get_feed(website: str) -> str:
    """Main MCP tool - discovers, parses, and summarizes RSS feeds

    Args:
        website: Can be RSS URL, website URL, or website name

    Returns:
        JSON string with articles or 'No feed found'
    """
```

**`functions/feed_extraction.py`**:
```python
def find_feed_uri(website: str) -> str:
    """Multi-strategy RSS feed discovery"""
    # 1. Check if already RSS URL (.xml, .rss, .atom)
    # 2. Check cache
    # 3. Try findfeed library
    # 4. Google search + findfeed

def parse_feed(feed_uri: str) -> dict:
    """Extract articles from RSS feed"""
    # Returns top 3 entries (HARDCODED - see line 117)
    # Each entry: {title, link, content}
```

**`functions/summarization.py`**:
```python
def summarize_content(content: str) -> str:
    """Summarize article using Llama 3.1 on Modal"""
    # Uses OpenAI-compatible API
    # Requires MODAL_API_KEY environment variable
```

#### Data Flow

1. User provides website name/URL
2. `find_feed_uri()` discovers RSS feed URL
3. `parse_feed()` extracts articles from feed
4. For each article: `summarize_content()` generates summary
5. Return JSON with {title, link, summary} for each article

### Client Component (rss-mcp-client)

**Flow**: `User Message → Gradio Chat → Anthropic API → Tool Call → MCP Client → Server → Response`

#### Key Classes and Functions

**`rss_client.py`**:
```python
# Global instances
RSS_CLIENT = MCPClientWrapper('https://...')  # MCP connection
BRIDGE = AnthropicBridge(RSS_CLIENT, api_key=...)  # LLM integration

async def send_message(message: str, chat_history: list):
    """Handle user input and update chat"""
```

**`client/mcp_client.py`**:
```python
class MCPClientWrapper:
    """Handles MCP protocol communication with retry logic"""

    async def list_tools(self) -> List[ToolDef]:
        """Discover available tools from server"""

    async def invoke_tool(self, tool_name: str, kwargs: Dict) -> ToolInvocationResult:
        """Execute tool on server with parameters"""
```

**`client/anthropic_bridge.py`**:
```python
class LLMBridge(ABC):
    """Abstract base for LLM provider integrations"""
    # Allows swapping Claude for GPT, etc.

class AnthropicBridge(LLMBridge):
    """Claude-specific implementation"""

    async def format_tools(self, tools: List[ToolDef]) -> List[Dict]:
        """Convert MCP tools to Anthropic tool schema"""

    async def submit_query(self, query: str, formatted_tools: List) -> Response:
        """Call Claude API with tools"""

    async def parse_tool_call(self, llm_response) -> Optional[Dict]:
        """Extract tool calls from Claude response"""
```

**`client/interface.py`**:
```python
async def agent_input(bridge: AnthropicBridge, chat_history: list) -> list:
    """Two-step conversation flow:
    1. User query → Claude → Tool call
    2. Tool result → Claude → Natural language response
    """
```

#### Data Flow

1. User sends message in chat
2. `format_chat_history()` converts Gradio format → Anthropic format
3. `bridge.process_query()` sends to Claude with available tools
4. Claude decides to call `get_feed` tool
5. `mcp_client.invoke_tool()` calls server via MCP
6. Server returns JSON articles
7. `agent_input()` sends results back to Claude for final response
8. User sees natural language summary with links

---

## Development Workflows

### Working with Git Submodules

**⚠️ CRITICAL**: Always update submodules before starting work!

```bash
# Clone with submodules
git clone --recursive https://github.com/gperdrizet/MCP-hackathon.git

# Or initialize after clone
git submodule update --init --recursive

# Update to latest submodule versions
git submodule update --remote

# Commit submodule updates to main repo
git add rss-mcp-server rss-mcp-client
git commit -m "Updated submodules"
```

### Making Changes to Server Code

```bash
cd rss-mcp-server
# Make changes to files
git add <files>
git commit -m "Description of changes"
git push

# Then update main repo to point to new commit
cd ..
git add rss-mcp-server
git commit -m "Updated rss-mcp-server"
git push
```

### Making Changes to Client Code

```bash
cd rss-mcp-client
# Make changes to files
git add <files>
git commit -m "Description of changes"
git push

# Then update main repo to point to new commit
cd ..
git add rss-mcp-client
git commit -m "Updated rss-mcp-client"
git push
```

### Testing Locally

**Server**:
```bash
cd rss-mcp-server
pip install -r requirements.txt
export MODAL_API_KEY="your_key_here"
python rss_server.py
# Server starts at http://localhost:7860
# MCP endpoint: http://localhost:7860/gradio_api/mcp/sse
```

**Client**:
```bash
cd rss-mcp-client
pip install -r requirements.txt
export ANTHROPIC_API_KEY="your_key_here"
# Edit rss_client.py to point to local server:
# RSS_CLIENT = MCPClientWrapper('http://localhost:7860/gradio_api/mcp/sse')
python rss_client.py
# Client starts at http://localhost:7861
```

### Deployment Process

Both components auto-deploy to HuggingFace Spaces on push:

1. Developer pushes to GitHub
2. GitHub Actions triggers (`.github/workflows/publish_hf_space.yml`)
3. Code syncs to HuggingFace Space
4. Gradio app automatically restarts
5. Changes live in ~1-2 minutes

**No manual deployment needed!**

---

## Key Conventions

### Code Style

1. **Python Style**: Follow PEP 8
2. **Docstrings**: Use triple-quoted strings with Args/Returns
3. **Type Hints**: Use where helpful (not enforced everywhere)
4. **Imports**: Standard library → Third-party → Local modules
5. **Line Length**: ~100 characters (not strict)

### Naming Conventions

- **Functions**: `snake_case`
- **Classes**: `PascalCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Private methods**: `_leading_underscore`
- **Async functions**: `async def` prefix (no special naming)

### Logging

**Pattern**:
```python
import logging

logger = logging.getLogger(__name__ + '.function_name')
logger.info('Message with %s', variable)  # Use string formatting
logger.error('Error: %s', error)
```

**Levels**:
- `DEBUG`: Detailed diagnostic info
- `INFO`: Progress and state changes (used most)
- `WARNING`: Recoverable issues
- `ERROR`: Errors that need attention

**Files**:
- Server logs: `rss-mcp-server/logs/rss_server.log`
- Client logs: `rss-mcp-client/logs/rss_client.log`

### Error Handling

**Pattern**:
```python
try:
    result = risky_operation()
except SpecificException as e:
    logger.error('Operation failed: %s', e)
    return fallback_value
```

**⚠️ Avoid**:
```python
except Exception as e:  # Too broad (but used in some places - technical debt)
    pass  # Silent failure (bad!)
```

**Best Practice**:
- Catch specific exceptions when possible
- Log all errors
- Provide fallback values or user-friendly messages
- Don't swallow exceptions silently

### Async/Await

**Patterns**:
```python
# Define async function
async def fetch_data():
    result = await external_api_call()
    return result

# Call async function
result = await fetch_data()

# Run from sync context (entry point only)
import asyncio
asyncio.run(fetch_data())
```

**Rules**:
- MCP client operations are async
- Anthropic API calls are sync (wrapped in async functions)
- Gradio event handlers can be async
- Use `asyncio.wait_for()` for timeouts

---

## Common Tasks

### Adding a New MCP Tool

1. **Define tool function** in `rss-mcp-server/functions/tools.py`:
```python
def new_tool(param1: str, param2: int) -> str:
    """Tool description for LLM

    Args:
        param1: Description of param1
        param2: Description of param2

    Returns:
        Description of return value
    """
    # Implementation
    return result
```

2. **Add to Gradio UI** in `rss-mcp-server/rss_server.py`:
```python
button.click(
    fn=tool_funcs.new_tool,
    inputs=[input1, input2],
    outputs=output,
    api_name='New Tool Name'  # This becomes MCP tool name
)
```

3. **Test locally** - tool auto-appears in MCP endpoint
4. **Client auto-discovers** - no client changes needed!

### Adding Support for Another LLM

1. **Create new bridge** in `rss-mcp-client/client/`:
```python
# openai_bridge.py
from client.anthropic_bridge import LLMBridge

class OpenAIBridge(LLMBridge):
    def __init__(self, mcp_client, api_key, model='gpt-4'):
        super().__init__(mcp_client)
        self.client = openai.OpenAI(api_key=api_key)
        self.model = model

    async def format_tools(self, tools):
        """Convert to OpenAI function schema"""
        # Implementation

    async def submit_query(self, query, formatted_tools):
        """Call OpenAI API"""
        # Implementation

    async def parse_tool_call(self, llm_response):
        """Extract function calls"""
        # Implementation
```

2. **Update main app** in `rss_client.py`:
```python
# Replace AnthropicBridge with OpenAIBridge
from client.openai_bridge import OpenAIBridge

BRIDGE = OpenAIBridge(
    RSS_CLIENT,
    api_key=os.environ['OPENAI_API_KEY'],
    model='gpt-4'
)
```

### Debugging MCP Connection Issues

**Check connection**:
```python
# In client code
is_connected = await RSS_CLIENT.check_connection()
print(f"Connected: {is_connected}")

# Get endpoint info
info = RSS_CLIENT.get_endpoint_info()
print(f"Endpoint: {info}")
```

**Common issues**:
1. **Server not running**: Start server first
2. **Wrong endpoint URL**: Check `/gradio_api/mcp/sse` path
3. **CORS errors**: HuggingFace Spaces handles this automatically
4. **Timeout**: Increase `timeout` parameter in MCPClientWrapper
5. **SSL errors**: Use `https://` for production, `http://` for local

**Enable debug logging**:
```python
logging.basicConfig(level=logging.DEBUG)
```

### Updating Dependencies

**Server** (`rss-mcp-server/requirements.txt`):
```txt
boilerpy3
feedparser
findfeed
googlesearch-python
gradio
mcp
openai
```

**Client** (`rss-mcp-client/requirements.txt`):
```txt
anthropic
gradio
mcp
```

**⚠️ Version pinning**: Currently unpinned (risky!) - consider pinning for stability

**Update process**:
1. Test locally with new versions
2. Update requirements.txt
3. Push to GitHub
4. Monitor HuggingFace Space rebuild
5. Test deployed version

---

## Environment Variables

### Required for Server

```bash
MODAL_API_KEY=<your_modal_api_key>
```
- **Purpose**: Authenticate with Modal for Llama 3.1 summarization
- **Get it**: https://modal.com/settings
- **Scope**: Server only
- **Fallback**: None - summarization fails without it

### Required for Client

```bash
ANTHROPIC_API_KEY=<your_anthropic_api_key>
```
- **Purpose**: Call Claude Haiku API
- **Get it**: https://console.anthropic.com/
- **Scope**: Client only
- **Fallback**: None - chat doesn't work without it

### Setting in HuggingFace Spaces

1. Go to Space settings
2. Navigate to "Variables and secrets"
3. Add secret with name and value
4. Restart space
5. Access via `os.environ['VAR_NAME']` in Python

---

## Testing Guidelines

### Current State
⚠️ **No tests exist yet** - this is a hackathon project

### Recommended Test Structure

```
rss-mcp-server/
├── tests/
│   ├── test_feed_extraction.py
│   ├── test_tools.py
│   └── test_summarization.py
└── pytest.ini

rss-mcp-client/
├── tests/
│   ├── test_mcp_client.py
│   ├── test_anthropic_bridge.py
│   └── test_interface.py
└── pytest.ini
```

### Test Examples

**Unit test** (`test_feed_extraction.py`):
```python
import pytest
from functions.feed_extraction import find_feed_uri

def test_direct_rss_url():
    """Test that direct RSS URLs are recognized"""
    url = "https://example.com/feed.xml"
    result = find_feed_uri(url)
    assert result == url

def test_website_name():
    """Test website name lookup"""
    result = find_feed_uri("hacker news")
    assert "news.ycombinator.com" in result
```

**Integration test** (`test_mcp_client.py`):
```python
import pytest
from client.mcp_client import MCPClientWrapper

@pytest.mark.asyncio
async def test_list_tools():
    """Test tool discovery"""
    client = MCPClientWrapper('http://localhost:7860/gradio_api/mcp/sse')
    tools = await client.list_tools()
    assert len(tools) > 0
    assert tools[0].name == 'Get RSS feed content'
```

**Mock test** (`test_anthropic_bridge.py`):
```python
from unittest.mock import Mock, patch
from client.anthropic_bridge import AnthropicBridge

@patch('client.anthropic_bridge.anthropic.Anthropic')
async def test_parse_tool_call(mock_anthropic):
    """Test tool call parsing"""
    # Setup mock response
    mock_response = Mock()
    mock_response.content = [
        Mock(type='tool_use', name='get_feed', input={'website': 'test.com'})
    ]

    bridge = AnthropicBridge(Mock(), 'fake_key')
    result = await bridge.parse_tool_call(mock_response)

    assert result['name'] == 'get_feed'
    assert result['parameters']['website'] == 'test.com'
```

---

## Troubleshooting

### Common Issues and Solutions

#### "No feed found" for valid websites

**Possible causes**:
1. Website doesn't have RSS feed
2. `findfeed` can't discover it
3. Google search blocked/rate-limited

**Solutions**:
```python
# Try direct feed URL instead
"https://example.com/feed"
"https://example.com/rss"
"https://example.com/atom.xml"

# Check logs for details
# Server logs show each discovery step
```

#### Summarization returns None

**Possible causes**:
1. Modal API key missing/invalid
2. Modal endpoint down
3. Content too long for model

**Solutions**:
```python
# Check environment variable
import os
print(os.environ.get('MODAL_API_KEY'))

# Add fallback in summarization.py line 71:
if response is not None:
    return response.choices[0].message.content
else:
    return "Summary unavailable"  # Fallback
```

#### MCP connection timeout

**Possible causes**:
1. Server not running
2. Network issues
3. Server overloaded

**Solutions**:
```python
# Increase timeout
RSS_CLIENT = MCPClientWrapper(
    'https://...',
    timeout=60.0,  # Increase from 30
    max_retries=5   # Increase from 3
)
```

#### Chat not responding

**Possible causes**:
1. Anthropic API key missing
2. Rate limit exceeded
3. MCP server down

**Solutions**:
1. Check API key in Space settings
2. Wait and retry (rate limits reset)
3. Test server independently
4. Check logs: `rss-mcp-client/logs/rss_client.log`

#### Gradio app won't start

**Possible causes**:
1. Missing dependencies
2. Port already in use
3. Syntax errors

**Solutions**:
```bash
# Reinstall dependencies
pip install -r requirements.txt --force-reinstall

# Check syntax
python -m py_compile rss_server.py

# Use different port
demo.launch(server_port=7862)
```

---

## Performance Optimization Tips

### Current Performance Characteristics

**Typical request**:
- Feed discovery: 2-5 seconds
- Content extraction: 1-3 seconds × 3 articles = 3-9 seconds
- Summarization: 2-4 seconds × 3 articles = 6-12 seconds
- **Total**: 11-26 seconds

### Optimization Opportunities

1. **Parallel summarization**:
```python
# Current: Sequential
for i, item in content.items():
    summary = summarization_funcs.summarize_content(item['content'])

# Better: Parallel
import asyncio
summaries = await asyncio.gather(*[
    summarization_funcs.summarize_content(item['content'])
    for item in content.values()
])
```

2. **Caching**:
```python
# Cache feed URIs (already done - FEED_URIS dict)
# Add: Cache parsed feeds with TTL
import time

FEED_CACHE = {}  # {uri: (content, timestamp)}
CACHE_TTL = 300  # 5 minutes

def parse_feed(feed_uri: str) -> dict:
    if feed_uri in FEED_CACHE:
        content, timestamp = FEED_CACHE[feed_uri]
        if time.time() - timestamp < CACHE_TTL:
            return content

    content = _parse_feed_impl(feed_uri)
    FEED_CACHE[feed_uri] = (content, time.time())
    return content
```

3. **Reduce article count**:
```python
# Currently hardcoded to 3 (line 117 in feed_extraction.py)
# Make configurable via tool parameter
def get_feed(website: str, limit: int = 3) -> str:
    # Pass limit to parse_feed()
```

4. **Skip summarization for short content**:
```python
if len(item['content']) < 500:  # Already short
    content[i]['summary'] = item['content'][:200] + "..."
else:
    summary = summarization_funcs.summarize_content(item['content'])
    content[i]['summary'] = summary
```

---

## Security Considerations

### Current Security Posture

**Good practices**:
- ✅ API keys in environment variables (not hardcoded)
- ✅ No database (no SQL injection risk)
- ✅ HuggingFace Spaces provides HTTPS

**Potential issues**:
- ⚠️ No input validation on website parameter
- ⚠️ Arbitrary URL fetching (SSRF risk)
- ⚠️ No rate limiting on client side
- ⚠️ Broad exception handling hides errors

### Recommended Improvements

1. **Input validation**:
```python
import re
from urllib.parse import urlparse

def validate_website_input(website: str) -> bool:
    """Validate user input before processing"""
    # Check length
    if len(website) > 500:
        return False

    # If it's a URL, validate it
    if '://' in website:
        try:
            parsed = urlparse(website)
            # Only allow http/https
            if parsed.scheme not in ['http', 'https']:
                return False
            # Block private IPs
            if parsed.hostname in ['localhost', '127.0.0.1', '0.0.0.0']:
                return False
        except:
            return False

    return True
```

2. **Rate limiting**:
```python
from collections import defaultdict
import time

RATE_LIMIT = defaultdict(list)  # {user_id: [timestamps]}
MAX_REQUESTS = 10  # per minute

def check_rate_limit(user_id: str) -> bool:
    now = time.time()
    # Clean old requests
    RATE_LIMIT[user_id] = [
        ts for ts in RATE_LIMIT[user_id]
        if now - ts < 60
    ]
    # Check limit
    if len(RATE_LIMIT[user_id]) >= MAX_REQUESTS:
        return False
    # Record request
    RATE_LIMIT[user_id].append(now)
    return True
```

3. **Content size limits**:
```python
MAX_CONTENT_SIZE = 1_000_000  # 1 MB

def _get_html(url: str) -> str:
    response = urllib.request.urlopen(request_params)
    content = response.read(MAX_CONTENT_SIZE)  # Limit size
    # ... rest of function
```

---

## API Reference

### MCP Server Tools

#### get_feed

**Endpoint**: `/gradio_api/mcp/sse`

**Tool Name**: `Get RSS feed content`

**Input**:
```json
{
  "website": "string"  // RSS URL, website URL, or website name
}
```

**Output**:
```json
{
  "0": {
    "title": "Article Title",
    "link": "https://example.com/article",
    "summary": "AI-generated summary of article content"
  },
  "1": { ... },
  "2": { ... }
}
```

**Error Output**:
```json
"No feed found"
```

**Examples**:
```python
# Direct RSS URL
get_feed("https://news.ycombinator.com/rss")

# Website URL
get_feed("https://techcrunch.com")

# Website name
get_feed("hacker news")
```

### MCP Client API

#### MCPClientWrapper

**Constructor**:
```python
MCPClientWrapper(
    endpoint: str,
    timeout: float = 30.0,
    max_retries: int = 3
)
```

**Methods**:

```python
async def list_tools() -> List[ToolDef]
# Discover available tools from server

async def invoke_tool(tool_name: str, kwargs: Dict[str, Any]) -> ToolInvocationResult
# Execute a tool with parameters

async def check_connection() -> bool
# Verify server is reachable

def get_endpoint_info() -> Dict[str, Any]
# Get connection configuration
```

#### AnthropicBridge

**Constructor**:
```python
AnthropicBridge(
    mcp_client: MCPClientWrapper,
    api_key: str,
    model: str = 'claude-3-haiku-20240307'
)
```

**Methods**:
```python
async def fetch_tools() -> List[ToolDef]
# Get tools from MCP server

async def format_tools(tools: List[ToolDef]) -> List[Dict[str, Any]]
# Convert to Anthropic schema

async def submit_query(query: str, formatted_tools: List) -> Response
# Call Claude API

async def parse_tool_call(llm_response: Response) -> Optional[Dict]
# Extract tool calls

async def execute_tool(tool_name: str, kwargs: Dict) -> ToolInvocationResult
# Run tool on server

async def process_query(query: str) -> Dict[str, Any]
# Full pipeline: query → tool call → result
```

---

## Contribution Guidelines

### For AI Assistants

When working on this codebase:

1. **Always read UPDATES.md first** to understand current state
2. **Check git submodule status** before making changes
3. **Test locally** before committing
4. **Update logs** when adding new features
5. **Follow existing patterns** - don't introduce new styles
6. **Comment complex logic** - this is a learning project
7. **Update this file** if you add new patterns or conventions

### Code Review Checklist

Before committing changes, verify:

- [ ] Code follows existing style conventions
- [ ] New functions have docstrings
- [ ] Error handling is appropriate
- [ ] Logging is added for important operations
- [ ] No hardcoded secrets or API keys
- [ ] Dependencies added to requirements.txt
- [ ] Changes tested locally
- [ ] Submodule commits pushed before main repo update
- [ ] UPDATES.md reflects new state if major changes

### Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring
- [ ] Documentation
- [ ] Other (describe)

## Component
- [ ] Server (rss-mcp-server)
- [ ] Client (rss-mcp-client)
- [ ] Main repo
- [ ] Documentation

## Testing
Describe how you tested changes

## Checklist
- [ ] Code follows style guide
- [ ] Added/updated docstrings
- [ ] Added/updated logging
- [ ] Tested locally
- [ ] Updated documentation
```

---

## Useful Commands

### Git Submodules

```bash
# Initialize submodules
git submodule update --init --recursive

# Update to latest
git submodule update --remote

# Status of all submodules
git submodule status

# Run command in all submodules
git submodule foreach 'git pull'

# Clone with submodules
git clone --recursive <repo_url>
```

### Local Development

```bash
# Server
cd rss-mcp-server
export MODAL_API_KEY="..."
python rss_server.py

# Client (in new terminal)
cd rss-mcp-client
export ANTHROPIC_API_KEY="..."
python rss_client.py

# View logs
tail -f rss-mcp-server/logs/rss_server.log
tail -f rss-mcp-client/logs/rss_client.log
```

### Debugging

```bash
# Python debugger
python -m pdb rss_server.py

# Interactive shell
python -i
>>> from functions import tools
>>> tools.get_feed("hacker news")

# Check imports
python -c "import gradio; print(gradio.__version__)"
```

### Deployment

```bash
# Force redeploy (push empty commit)
git commit --allow-empty -m "Trigger redeploy"
git push

# Check HuggingFace Space status
# Visit: https://huggingface.co/spaces/Agents-MCP-Hackathon/rss-mcp-server
```

---

## Learning Resources

### MCP Resources
- **Official Docs**: https://modelcontextprotocol.io/
- **Python SDK**: https://github.com/modelcontextprotocol/python-sdk
- **Gradio MCP**: https://www.gradio.app/guides/mcp

### Gradio Resources
- **Docs**: https://gradio.app/docs
- **Chatbot Guide**: https://gradio.app/docs/chatbot
- **Blocks Guide**: https://gradio.app/guides/blocks

### Anthropic Resources
- **Claude Docs**: https://docs.anthropic.com/
- **Tool Use**: https://docs.anthropic.com/claude/docs/tool-use
- **Python SDK**: https://github.com/anthropics/anthropic-sdk-python

### Modal Resources
- **Docs**: https://modal.com/docs
- **vLLM Guide**: https://modal.com/docs/examples/vllm_inference

---

## FAQ for AI Assistants

**Q: Where is the actual code?**
A: In the git submodules: `rss-mcp-server/` and `rss-mcp-client/`. Run `git submodule update --init --recursive` first!

**Q: Can I modify files directly in submodule directories?**
A: Yes! But commit in the submodule first, push, then update the main repo reference.

**Q: How do I test MCP communication locally?**
A: Start server (port 7860), then start client and point it to `http://localhost:7860/gradio_api/mcp/sse`.

**Q: What if I don't have API keys?**
A: Server needs MODAL_API_KEY, client needs ANTHROPIC_API_KEY. Cannot function without them.

**Q: Where are tests?**
A: They don't exist yet. See "Testing Guidelines" section for recommendations.

**Q: Can I use a different LLM than Claude?**
A: Yes! Implement a new `LLMBridge` subclass. See "Adding Support for Another LLM" section.

**Q: Why only 3 articles?**
A: Hardcoded limit (line 117 in `feed_extraction.py`) - technical debt. Should be configurable.

**Q: How do I add a new tool?**
A: Add function to `tools.py`, add Gradio button in `rss_server.py`. Client auto-discovers it.

**Q: What's the deployment process?**
A: Push to GitHub → GitHub Actions → HuggingFace Spaces. Fully automated.

**Q: How do I debug MCP issues?**
A: Enable debug logging (`logging.basicConfig(level=logging.DEBUG)`), check both server and client logs.

---

## Version History

### 1.0 (November 17, 2025)
- Initial CLAUDE.md creation
- Comprehensive codebase documentation
- Development workflow guide
- API reference
- Troubleshooting guide

---

## Maintenance Notes

**Update this file when**:
- New tools are added to MCP server
- Architecture changes significantly
- New conventions are established
- Common troubleshooting issues are discovered
- Development workflow changes

**Keep synchronized with**:
- README.md (user-facing docs)
- UPDATES.md (status report)
- Actual codebase structure

---

*This guide is maintained for AI assistants working with the codebase. For user-facing documentation, see README.md. For project status, see UPDATES.md.*
