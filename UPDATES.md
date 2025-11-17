# MCP Hackathon 2025 - Project Status Report

**Project**: RSS Feed Reader with Model Context Protocol
**Author**: George Perdrizet
**Last Updated**: November 17, 2025
**Repository**: https://github.com/gperdrizet/MCP-hackathon

---

## Executive Summary

This project is a hackathon demonstration of the Model Context Protocol (MCP), implementing an intelligent RSS feed reader system. The solution consists of two HuggingFace Spaces that communicate via MCP: a server that exposes RSS feed tools and a client that provides an agentic chatbot interface powered by Claude Haiku.

**Current Status**: ~70% complete and functional. Both spaces are deployed and operational with core functionality working end-to-end.

---

## Project Purpose

**Problem Statement**: Users love RSS feeds but struggle to keep up with the volume of content from multiple subscriptions.

**Solution**: An AI-powered assistant that can discover, parse, and summarize RSS feed content on behalf of users through natural language conversation.

**Technical Goals**:
- Demonstrate MCP protocol for tool communication between services
- Deploy fully functional demo on HuggingFace Spaces
- Integrate multiple AI models (Claude for orchestration, Llama for summarization)
- Handle complex RSS feed discovery and content extraction

---

## Repository Structure

This repository serves as the main project hub and contains two components as git submodules:

```
MCP-hackathon/
├── README.md                    # Main project documentation
├── LICENSE                      # Apache 2.0 license
├── assets/
│   └── engineering_diagram.jpg  # System architecture diagram
├── rss-mcp-server/             # Git submodule - MCP server
│   ├── rss_server.py           # Gradio app with MCP server
│   ├── functions/
│   │   ├── tools.py            # MCP tool definitions
│   │   ├── feed_extraction.py  # RSS feed discovery and parsing
│   │   └── summarization.py    # Content summarization via Modal
│   ├── assets/
│   │   └── html.py             # UI templates
│   └── requirements.txt
└── rss-mcp-client/             # Git submodule - MCP client
    ├── rss_client.py           # Gradio chatbot app
    ├── client/
    │   ├── mcp_client.py       # MCP client wrapper
    │   ├── anthropic_bridge.py # Claude API integration
    │   └── interface.py        # Chat flow control
    └── requirements.txt
```

### Submodule Repositories

- **Server**: https://github.com/gperdrizet/rss-mcp-server
- **Client**: https://github.com/gperdrizet/rss-mcp-client

Both submodules have independent version control and CI/CD pipelines.

---

## What's Been Implemented

### ✅ RSS MCP Server (rss-mcp-server)

**Status**: Core functionality complete and working

**Implemented Features**:

1. **MCP Server Integration** (`rss_server.py`)
   - Gradio-based interface with `mcp_server=True` enabled
   - Exposes tools via MCP SSE (Server-Sent Events) endpoint
   - Hosted at: https://huggingface.co/spaces/Agents-MCP-Hackathon/rss-mcp-server

2. **RSS Feed Discovery** (`functions/feed_extraction.py`)
   - Direct RSS feed URL handling (recognizes .xml, .rss, .atom)
   - Website URL to RSS feed discovery using `findfeed` library
   - Fallback to Google search for finding websites by name
   - Intelligent caching of discovered feed URIs

3. **Content Extraction** (`functions/feed_extraction.py`)
   - RSS feed parsing with `feedparser`
   - Extraction of article content from feeds
   - Web scraping fallback using `boilerpy3` for full article text
   - HTML cleaning and text extraction with regex
   - Currently extracts top 3 entries per feed

4. **AI-Powered Summarization** (`functions/summarization.py`)
   - Integration with Modal serverless platform
   - Uses Meta-Llama-3.1-8B-Instruct model
   - OpenAI-compatible API interface
   - 50-word summaries of article content

5. **Tool Definition** (`functions/tools.py`)
   - `get_feed(website: str)` - Main MCP tool
   - Accepts website names, URLs, or direct RSS feed links
   - Returns JSON with title, summary, and link for each article
   - Handles errors gracefully ("No feed found" responses)

6. **Logging and Observability**
   - Rotating file handler (100KB per file, 10 backups)
   - Comprehensive logging throughout the pipeline
   - Stored in `logs/rss_server.log`

### ✅ RSS MCP Client (rss-mcp-client)

**Status**: Core functionality complete and working

**Implemented Features**:

1. **MCP Client Wrapper** (`client/mcp_client.py`)
   - Robust SSE client implementation
   - Connection management with retry logic (max 3 retries)
   - Exponential backoff (2^attempt seconds)
   - Timeout handling (30 seconds default)
   - Tool listing and invocation
   - Comprehensive error handling (MCPConnectionError, MCPTimeoutError)

2. **Claude Integration** (`client/anthropic_bridge.py`)
   - LLM Bridge abstraction for multi-provider support
   - Anthropic-specific implementation
   - Uses Claude Haiku 3 (`claude-3-haiku-20240307`)
   - Tool format conversion (MCP → Anthropic tool schema)
   - Intelligent type mapping for tool parameters
   - Tool call parsing and execution

3. **Chat Interface** (`client/interface.py`)
   - Gradio chatbot UI with message history
   - Two-step conversation flow:
     - Initial query → tool call
     - Tool results → formatted response
   - Chat history management
   - Format conversion for Anthropic API

4. **Main Application** (`rss_client.py`)
   - Gradio Blocks interface
   - MCP server connection button
   - Tool discovery and display
   - Async message handling
   - Hosted at: https://huggingface.co/spaces/Agents-MCP-Hackathon/rss-mcp-client

5. **Logging and Debugging**
   - Rotating file handler (100KB per file, 10 backups)
   - Detailed operation logging
   - Stored in `logs/rss_client.log`

### ✅ Infrastructure & DevOps

1. **Git Submodules**
   - Clean separation of concerns
   - Independent versioning
   - Modular development workflow

2. **GitHub Actions**
   - CI/CD pipeline for HuggingFace Spaces deployment
   - Both client and server have `publish_hf_space.yml` workflows
   - Automated synchronization with HF Spaces

3. **Documentation**
   - Main README with architecture diagram
   - Component-specific READMEs
   - HuggingFace Space metadata

---

## What's Working Well

### 🎯 Core Functionality
- **End-to-End MCP Communication**: Client successfully connects to server and invokes tools
- **RSS Feed Discovery**: Multi-strategy approach (direct URL, findfeed, Google search) is robust
- **Content Extraction**: Successfully extracts content from various RSS feed formats
- **AI Summarization**: Modal integration works reliably with Llama 3.1
- **Chatbot UX**: Natural conversation flow with Claude Haiku
- **Error Handling**: Graceful degradation when feeds can't be found or content can't be extracted

### 🚀 Technical Excellence
- **Retry Logic**: Exponential backoff prevents cascading failures
- **Async Operations**: Proper asyncio usage for non-blocking operations
- **Type Safety**: Dataclasses for structured data (ToolDef, ToolParameter, ToolInvocationResult)
- **Abstraction**: LLMBridge pattern allows easy integration of other LLM providers
- **Logging**: Comprehensive logging aids debugging and monitoring

### 📦 Deployment
- **HuggingFace Spaces**: Both services deployed and accessible
- **SSE Connection**: Reliable server-sent events communication
- **No Infrastructure Management**: Serverless deployment reduces complexity

---

## What's Not Working / Issues

### 🐛 Known Issues

1. **Limited Feed Results**
   - Currently hardcoded to return only 3 entries (line 117 in `feed_extraction.py`)
   - Should be configurable or return more items by default

2. **Summarization Failures**
   - No fallback when Modal API is unavailable or errors
   - Could return original content or feed summary as backup
   - Silent failures in error handling (line 66-68 in `summarization.py`)

3. **Content Extraction Limitations**
   - Web scraping doesn't work for all sites (paywalls, JavaScript-heavy sites)
   - Some RSS feeds may have malformed content
   - No handling for non-English content

4. **MCP Client Robustness**
   - Task cleanup in error scenarios is complex (lines 183-198 in `mcp_client.py`)
   - Potential for orphaned async tasks
   - Connection state management could be improved

5. **Chat History Management**
   - No persistence between sessions
   - Limited context window management
   - Could exceed token limits on long conversations

6. **UI/UX Gaps**
   - No loading indicators during slow operations
   - Limited error messages shown to users
   - No way to cancel in-progress requests

### ⚠️ Technical Debt

1. **Commented Code**
   - Multiple sections of commented code should be removed or implemented
   - Examples: lines 95-104 in `feed_extraction.py`, lines 32-40 in `summarization.py`

2. **Hardcoded Values**
   - Feed entry limit hardcoded to 3
   - Timeout values not configurable
   - API endpoints hardcoded

3. **Error Handling**
   - Broad exception catching in several places
   - Some errors swallowed without proper handling
   - Need more specific exception types

4. **Testing**
   - No unit tests
   - No integration tests
   - No CI/CD testing pipeline

5. **Configuration Management**
   - API keys via environment variables (good)
   - But no configuration file for other settings
   - No validation of required environment variables at startup

---

## What's Left to Do

### 🎯 High Priority (Complete Core Vision)

1. **Configurable Feed Limits**
   - Add parameter to `get_feed()` for number of entries
   - Update MCP tool schema to include this parameter
   - Default to 5-10 entries instead of 3

2. **Better Error Messaging**
   - User-friendly error messages in chat interface
   - Specific guidance when feeds aren't found
   - Retry suggestions for failed operations

3. **Content Fallbacks**
   - Return feed description if summarization fails
   - Return raw content if scraping fails
   - Always provide something useful to the user

4. **Testing Suite**
   - Unit tests for feed extraction
   - Mock tests for MCP client
   - Integration tests for end-to-end flow

5. **Documentation Improvements**
   - API documentation for MCP tools
   - Architecture documentation (this partially addresses it)
   - Deployment guide
   - Troubleshooting guide

### 🔮 Medium Priority (Enhanced Features)

6. **Feed Subscription Management**
   - Allow users to save favorite feeds
   - Persistent storage for subscriptions
   - Batch processing of multiple feeds

7. **Advanced Summarization**
   - Multiple summary lengths (brief, detailed)
   - Key points extraction
   - Category/topic detection

8. **Search and Filter**
   - Search within feed results
   - Date range filtering
   - Topic/keyword filtering

9. **Caching Layer**
   - Cache feed content to reduce API calls
   - Redis or similar for distributed caching
   - TTL management for fresh content

10. **Multiple LLM Support**
    - Add OpenAI bridge
    - Add local model support
    - Model selection in UI

### 🌟 Low Priority (Nice to Have)

11. **Analytics and Monitoring**
    - Track most popular feeds
    - Monitor API usage and costs
    - Performance metrics dashboard

12. **Multi-language Support**
    - Detect feed language
    - Translate summaries
    - i18n for UI

13. **Rich Media Handling**
    - Extract and display images
    - Handle podcast RSS feeds
    - Video content summaries

14. **Export Features**
    - Export results to Markdown
    - Email digests
    - Integration with note-taking apps

15. **Advanced UI Features**
    - Dark mode
    - Customizable themes
    - Mobile-responsive design

---

## What to Do Next

### Immediate Actions (Next 24-48 hours)

1. **Fix Critical Bugs**
   - Remove hardcoded limit of 3 entries or make it configurable
   - Add better error handling for Modal API failures
   - Improve user-facing error messages

2. **Code Cleanup**
   - Remove all commented code (decide: implement or delete)
   - Add docstring improvements where missing
   - Fix pylint warnings

3. **Basic Testing**
   - Write tests for `find_feed_uri()` function
   - Test MCP client connection handling
   - Test error scenarios

### Short Term (Next Week)

4. **Documentation**
   - Complete this UPDATES.md
   - Create CLAUDE.md for AI assistant guidance
   - Add CONTRIBUTING.md guide
   - Improve code comments

5. **Configuration Management**
   - Create config.yaml for settings
   - Add environment variable validation
   - Document all required environment variables

6. **Enhanced Features**
   - Implement configurable entry limits
   - Add content fallback mechanisms
   - Improve caching strategy

### Medium Term (Next 2-4 Weeks)

7. **Robustness**
   - Comprehensive error handling
   - Add circuit breaker pattern for external APIs
   - Implement request rate limiting

8. **Monitoring**
   - Add basic metrics collection
   - Set up error alerting
   - Create simple dashboard

9. **User Features**
   - Feed subscription management
   - Search and filter capabilities
   - Export functionality

---

## Development Notes

### Key Design Decisions

1. **Git Submodules**: Chosen to keep client and server independently deployable while maintaining a unified project view

2. **Gradio**: Selected for rapid prototyping and built-in MCP support

3. **Claude Haiku**: Chosen for cost-effectiveness and speed for this demo

4. **Modal for Summarization**: Serverless GPU inference reduces infrastructure complexity

5. **MCP over SSE**: Server-Sent Events chosen for simplicity over WebSocket complexity

### Performance Characteristics

- **Feed Discovery**: 2-5 seconds (includes Google search if needed)
- **Content Extraction**: 1-3 seconds per article
- **Summarization**: 2-4 seconds per article via Modal
- **Total Response Time**: 10-20 seconds for typical 3-article request
- **MCP Connection**: <1 second with retry logic

### Resource Requirements

- **Server**: Minimal (CPU-bound, web scraping)
- **Client**: Minimal (mostly API calls)
- **External APIs**:
  - Anthropic API (Claude Haiku)
  - Modal API (Llama 3.1)
  - Google Search API
  - Various RSS feeds

### Known Limitations

1. Some websites block scraping (User-Agent checks, rate limiting)
2. Paywalled content cannot be accessed
3. JavaScript-rendered content may not be extractable
4. Large feeds (100+ items) may cause timeouts
5. Concurrent requests limited by external API rate limits

---

## Success Metrics

### Hackathon Goals (Achieved ✓)

- ✅ Working MCP server and client
- ✅ Deployed to HuggingFace Spaces
- ✅ End-to-end demo functionality
- ✅ ~70% of planned features implemented
- ✅ Clean, modular architecture

### Technical Goals (Achieved ✓)

- ✅ Robust error handling with retries
- ✅ Async operations throughout
- ✅ Clean separation of concerns
- ✅ Comprehensive logging
- ✅ Type-safe data structures

### Outstanding Goals (In Progress ⏳)

- ⏳ Complete test coverage
- ⏳ Full documentation
- ⏳ All planned features (70% → 100%)
- ⏳ Production-ready error handling
- ⏳ Performance optimization

---

## Conclusion

This project successfully demonstrates the Model Context Protocol in a real-world application. The RSS feed reader works end-to-end, showcasing how MCP enables seamless tool communication between services. The architecture is clean, extensible, and production-ready with some additional work.

The project has achieved its core hackathon goals and provides a solid foundation for further development. The remaining 30% of work is primarily polish, testing, and enhanced features rather than core functionality.

**Recommendation**: Focus next on code cleanup, testing, and the high-priority items listed above to bring the project to production quality.

---

## References

- **Live Demos**:
  - Server: https://huggingface.co/spaces/Agents-MCP-Hackathon/rss-mcp-server
  - Client: https://huggingface.co/spaces/Agents-MCP-Hackathon/rss-mcp-client

- **Source Code**:
  - Main: https://github.com/gperdrizet/MCP-hackathon
  - Server: https://github.com/gperdrizet/rss-mcp-server
  - Client: https://github.com/gperdrizet/rss-mcp-client

- **Technologies**:
  - Model Context Protocol: https://modelcontextprotocol.io/
  - Gradio: https://gradio.app/
  - Anthropic Claude: https://www.anthropic.com/
  - Modal: https://modal.com/

- **Author**: George Perdrizet (https://www.linkedin.com/in/gperdrizet/)
