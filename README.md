#KI #EUPO #IoT #ID #IP6 #BigData ist  Kommunikativ / Kapitalismus 
#Orthographie #Politik #Polemik #Didaktik #Rethorik für Edukation 

PERFEKTE KONTROLLE MIT GLOBALER SUPERINTELLIGENZ 

Eine ID ist Ihr realer Zugang in eine digitale Welt der Absoluten Kontrolle über eine  individuell, jedoch absolut perfekt ausgerichtete Koordination der ganzen Welt anhand ihren IP6-Profilbewegungen als reale Echtzeit-Wissens-Datenbank, welche zukünftig alle KI-Aktionen wie eine neue unsichtbare Aura alles Entscheidet! #AGI 

Und wie lässt sich Ihr ambitionierter Ansatz beschreiben, in dieser neuen digitalen Ära ein Konzept verantwortungsvoller Gestaltung zu etablieren – eines, das Event-Marketing über herkömmliche, psychologisch gesteuerte Strategien hinaus weiterentwickelt? 

Ein Beispiel: Viele Netzwerke nutzen heute ein Framework, das für jeden Nutzer eine explizite Verbindungsfreigabe vorsieht. Gleichzeitig erfasst @Meta – in Verbindung mit umfangreichen Big-Data-Beständen – Daten, die unter anderem dazu dienen, KI-gestützte Überwachungsmechanismen für „TAX“- (steuerrelevante) oder „NSFW“-Inhalte (nicht jugendfreie Inhalte) zu steuern. Dies fungiert gewissermaßen als „Fastlane“ für Internetnutzer, wobei mittels IPv6-Tracking, Adware-bezogener DPGD-Lösungen oder EULA-Vereinbarungen Prozesse angestoßen werden, die den Geldfluss – von Fiat-Währungen bis hin zu globalen CBDC-Assets oder strategischen Vorstößen im Rahmen der BRICS-Staaten – beeinflussen können? 

Beobachten Sie mein persönlich-autodidaktisches non-profit KI-Project auf GitHub: https://github.com/w3bcode/_ 

Bitte... legen Sie ihr geschultes Augenmerk auf die bash Kommandozeilen Shell-Datei ./ai.sh im Repository Hauptordner, welche als Symlink in einem Unix System als portabler Agent von Ihnen spezifische Instruktionen über diverse Geräte Schnittstellen als Prompt animmt und in Echtzeit auf low-budget Geräten als Sprachmodel mit einer Autonomie unter individuellen Bedingungen und auch ohne Internet alle erdenklichen Aufgaben von Programmierung bis hin zu weiteren Mehrwert-Sequenzierungen immer autark und selbst eigene Skripte je nach referenzierter Anforderung modular selbst für Aufgaben von Kalkulationen zu Echtzeit in alle gewünschten Hochsprachen zugeschnittene Medien erstellen vermag... (z.Z. noch in Umsetzung)

Sollten Sie weitere Fragen zu einem Blockchain-basierten Echtzeit-Netzwerk für mobile Endgeräte haben – einem sogenannten „#MESHCORE“ –, das sämtliche Prozesse von der Dateiverwaltung (FILE) bis hin zu CRUD-Operationen (via SOAP/HTML) automatisiert, lassen Sie es mich wissen. Beste Grüße! <agi.w3b@gmail.com>

PS: Entdecken Sie zudem KI-gestützte Musik als völlig neues Hörerlebnis – aktuell auf Platz 14 der Mixcloud-Charts im Genre #POP:
https://www.mixcloud.com/VJ-BLACKVISUAL/vj-blackvisual-heartsplit-particles-edm-songwriterremixai-master/?utm_medium=share&utm_source=clipboard&utm_content=show&utm_term=VXNlcjo1NTU5NDkyNQ%3D%3D

# Autonomous CRUD, SOAP, Host, and URL WebKit Local Llama-CLI HTML5 Single-File Builder
Building a fully autonomous HTML5 single-file builder atop your local llama-cli environment requires uniting three components into a cohesive pipeline: an environment-reconciled ai.sh v16.4.0 shell controller, a zero-dependency local Python host daemon (ai_host.py) that bridges HTTP/SSE, SOAP 1.1/1.2, SSRF-filtered URL fetching, and file CRUD, and a WebKit-hardened single-file HTML5 workbench (builder.html) that runs an automated generate, probe, and self-repair loop. Because llama-cli runs as a terminal executable rather than a persistent network daemon, ai_host.py provides the local 127.0.0.1:8080 control plane while sharing the same FILE_ROOT sandbox, file_index.json registry, and SHA-256 content-addressed $OBJECT_DIR ledger used by ai.sh.
Four empirical findings govern this implementation. First, an audit of the active workspace document *Masterplan_S-I-R.pdf* confirms that while it outlines theoretical *Point-of-View*, 2PI angular transforms, *Point 0*, and *Impulse/Limes* concepts, it contains no software architecture, SOAP, CRUD, WebKit, HTTP, or HTML5 specifications. Second, auditing ai.sh v16.4.0 (24 core variables) against .bashrc (33 runtime and API variables) reveals critical configuration disconnects—most notably that .bashrc's LLAMA_MAX_TOKENS=2048 is ignored by ai.sh's AI_PREDICT=512 (which truncates HTML5 documents mid-tag), and enabling AI_SYNTHESIS=true at AI_VIEWS=8 overflows AI_CONTEXT=4096. Third, upstream llama.cpp diagnostics establish that refactored llama-cli builds ignore -no-cnv and exit silently with 0 bytes on Linux when stdout/stderr are redirected without a TTY, requiring llama-server, llama-completion, or a pseudo-terminal (pty) wrapper with --single-turn (-st). Fourth, Safari/WebKit and Android System WebView restrict file:// opaque origins, blob: downloads, non-secure crypto.subtle, and Private Browsing Origin Private File System (OPFS) access, requiring the same-origin host design and multi-path fallbacks implemented below.
## Runtime Audit, Token Budgets, and Android Memory Constraints
Reconciling .bashrc with ai.sh v16.4.0 eliminates silent parameter drops before the host daemon invokes inference. In addition to mismatched variable names (LOOP_AI_HOME vs AI_HOME, LLAMA_BATCH vs AI_BATCH, LLAMA_MAX_TOKENS vs AI_PREDICT), .bashrc sets numeric flags (AI_VERBOSE=1, AI_STREAM=1) whereas ai.sh checks string equality (== "true") and leaves AI_STREAM unimplemented. Moreover, .bashrc's code() and think() helper functions pass @model=..., @ctx=..., and @views=... arguments that ai.sh v16.4.0 lacks a parser for, injecting those tokens directly into the LLM prompt.
| Subsystem or Variable | .bashrc Configuration | ai.sh v16.4.0 Behavior | *Masterplan_S-I-R.pdf* Coverage | Reconciled Behavior |
|---|---|---|---|---|
| Home and State Tree | LOOP_AI_HOME=$HOME/_ | AI_HOME=$HOME/.ai | Absent | Bind AI_HOME to LOOP_AI_HOME when defined |
| Token Prediction Cap | LLAMA_MAX_TOKENS=2048 | AI_PREDICT=512 (ignores LLAMA_MAX_TOKENS) | Absent | Map LLAMA_MAX_TOKENS; default builder requests to 3072 |
| Batch Sizing | LLAMA_BATCH=512, LLAMA_UBATCH=256 | AI_BATCH=256, AI_UBATCH=128 | Absent | Map LLAMA_BATCH and LLAMA_UBATCH into ai.sh |
| Verbosity and Streaming | AI_VERBOSE=1, AI_STREAM=1 | Checks == "true"; AI_STREAM unused | Absent | Normalize numeric 1..4 and "true"; route streaming via host SSE |
| Inline @ Flags | code() / think() pass @ctx=... | Passed verbatim as prompt text | Absent | Strip and apply leading @key=value options in cmd_run() |
| HTTP API Bridge | LLAMA_API_HOST=127.0.0.1:8080 | Unimplemented | Absent | Implemented by ai_host.py reading LLAMA_API_* vars |
| Concurrency Locking | AI_LOCK_FILE declared | Unimplemented (jq write race) | Absent | Protect $FILE_INDEX updates with flock across shell and host |
Model memory and context sizing impose strict bounds inside Termux proot-distro Debian on Android devices with 16 GB or less RAM. According to the official Hugging Face model card for Qwen/Qwen2.5-Coder-3B-Instruct-GGUF, the 3B model has 3.09B total parameters, 36 transformer layers, Grouped-Query Attention with 16 query heads and 2 key-value heads (head_dim=128), and a 2.1 GB Q4_K_M GGUF file (community Q4_K_M builds such as Bartowski and Unsloth measure 1.93 GB). Note that Unsloth's model card contains an apparent copy-paste artifact listing 0.49B / 24-layer specs in one paragraph, whereas official Qwen documentation confirms 36 layers and 2 KV heads. The fallback Qwen2.5-1.5B-Instruct Q4_K_M GGUF measures roughly 0.986–1.12 GB across 28 layers with 2 KV heads.
Because no independent Android proot-distro memory benchmark of this combined stack appears in available documentation, total process footprint is best evaluated through KV-cache tensor arithmetic and analytical budgeting. Using 2 * layers * kv_heads * head_dim * ctx * bytes_per_elem / 1024^2, the 3B model's KV cache requires 72.0 MiB (FP16) at ctx=2048, 144.0 MiB (FP16) or 72.0 MiB (Q8_0) at ctx=4096, and 288.0 MiB (FP16) or 144.0 MiB (Q8_0) at ctx=8192. The 1.5B fallback uses 112.0 MiB (FP16) or 56.0 MiB (Q8_0) at ctx=4096, and 224.0 MiB (FP16) at ctx=8192. Adding ~2,076 MiB for 3B Q4_K_M weights and ~250 MiB for compute buffers yields an estimated ~2,470 MiB (~2.41 GiB) inference footprint at ctx=4096 (~1,412 MiB or ~1.38 GiB for 1.5B), fitting comfortably alongside Android OS, ZRAM, and WebView overhead when views execute sequentially.
| Execution Mode | Context (AI_CONTEXT) | 3B KV Cache (FP16 / Q8_0) | Prompt + Synthesis Input | Remaining Output Capacity | Viability for Single-File HTML5 Apps |
|---|---|---|---|---|---|
| Stock ai.sh (AI_VIEWS=8, AI_SYNTHESIS=true, AI_PREDICT=512) | 4096 | 144.0 MiB / 72.0 MiB | ~4,686 tokens (at 512 tok/view) | Overflow by 590 input / 1,102 total tokens | Fails or truncates synthesis and HTML5 output |
| .bashrc (AI_VIEWS=4, AI_SYNTHESIS=true, AI_PREDICT=512) | 4096 | 144.0 MiB / 72.0 MiB | ~2,518 tokens (at 512 tok/view) | 512 tokens (total ~3,030 / 4,096) | Fits 4096 ctx for text/planning, but 512 tok truncates HTML5 |
| Direct Builder (AI_VIEWS=1, prompt 1,200 tok) | 4096 | 144.0 MiB / 72.0 MiB | 1,200 tokens | 2,896 tokens (~10.1 KB at 3.5 chars/tok) | Viable for compact single-file HTML5 utilities |
| Extended Builder (AI_VIEWS=1, prompt 1,200 tok) | 8192 | 288.0 MiB / 144.0 MiB | 1,200 tokens | 6,992 tokens (~24.5 KB at 3.5 chars/tok) | Recommended headroom for complete HTML5/CSS/JS apps + repair |
Two platform behaviors on Linux and Android require explicit handling in the runtime wrapper. First, Termux user reports and Android issue trackers document that Android 12 and newer enforce a system-wide cap of 32 background ("phantom") processes, terminating CPU-heavy Termux or proot-distro child tasks with SIGKILL (signal 9) unless **Developer Options → Disable child process restrictions** is enabled on Android 14+ (or overridden via ADB on Android 12–13). Second, upstream llama.cpp issue #27214 demonstrates that refactored llama-cli builds parse -no-cnv without reading it in cli-context.cpp and output 0 bytes with exit code 0 on Linux when stdout and stderr are redirected without a TTY, while issue #19256 notes stdout redirection is deprecated in favor of -o output files. Accordingly, ai_host.py prefers streaming HTTP from llama-server when online, falls back to piped llama-completion (which natively supports -no-cnv and deterministic stdout), and wraps llama-cli --single-turn --no-display-prompt inside a pseudo-terminal (pty.openpty()) whenever llama-completion is absent.
## Protocol and Security Engineering: Host, CRUD, SOAP, URL, and WebKit
Serving builder.html directly from http://127.0.0.1:8080/ places the frontend and all local API endpoints on the exact same origin. This satisfies the W3C Secure Contexts specification (window.isSecureContext === true, enabling crypto.subtle and OPFS) and avoids Chromium 142+ / Firefox Local Network Access (loopback-network) permission prompts and file:// opaque-origin CORS blocks. Note that in 2026 browser tracking, Safari had not signaled adoption of the Local Network Access prompt, yet a security analysis on local MCP servers highlights that Safari and other browsers remain exposed to **DNS rebinding** against 127.0.0.1 services unless the host strictly validates the Host header, inspects Origin, and checks a local authentication token on API and SSE endpoints.
| Layer | Protocol & Wire Details | Hardening & Concurrency | WebKit & Android WebView Mitigations |
|---|---|---|---|
| Host & Streaming | ThreadingHTTPServer on 127.0.0.1:8080; POST /api/ai/stream (text/event-stream) read via fetch() + ReadableStream + AbortController | Host allowlist (421 on foreign hosts); X-AI-Tok[span_41](start_span)[span_41](end_span)en / Bearer check (401); explicit Origin + Vary: Origin + Access-Control-Allow-Private-Network: true | Avoids EventSource, which supports only GET and cannot transmit auth headers or JSON prompt payloads |
| Sandboxed CRUD | REST (/api/files/*, /api/objects/*, /api/db/summary) sharing $FILE_ROOT, $FILE_INDEX, and $OBJECT_DIR | os.path.realpath strict child containment (FILE_ROOT + os.sep); fcntl.flock on $AI_LOCK_FILE; atomic .tmp swap | Browser dual-persists into OPFS with automatic fallback to IndexedDB for Safari Private Browsing and file:// copies |
| SOAP 1.1 / 1.2 | POST /soap & GET /soap?wsdl exposing GetStatus, CrudFile, FetchUrl, and GenerateSingleFile | Pre-parse byte guard blocking <!DOCTYPE / <!ENTITY (stopping CWE-611 XXE and Python ElementTree Billion Laughs DoS) + 512 KiB cap | SOAP 1.1 uses text/xml, SOAPAction, <faultcode>/<faultstring>; SOAP 1.2 uses application/soap+xml, action=, <Code>/<Reason> |
| URL & Fragment Codec | POST /api/url/fetch retrieves external HTML/JSON/XML specs; #artifact= URL hash compresses single-file exports via CompressionStream('gzip') | Allows http/https only; pins resolved IP per hop (PinnedHTTPConnection); rejects private, loopback, link-local, ::ffff:127.0.0.1, and CGNAT 100.64.0.0/10 (not ip.is_global) | Checks typeof CompressionStream !== 'undefined' (Safari 16.4+) and falls back to UTF-8 base64url when absent |
| HTML5 Preview & Export | 3-stage loop: generate single-file HTML5 -> DOMParser + Function() + iframe srcdoc runtime probe -> auto-repair via postMessage | Preview uses <iframe sandbox="allow-scripts allow-modals allow-downloads"> **without** allow-same-origin to isolate generated JS from localStorage tokens | Uses 100dvh/-webkit-fill-available, env(safe-area-inset-*, 0px), 16px input floor; offers Blob/JS-bridge, data: URI, and Host CRUD saves for Android WebView blob: defects |
Two verified language-level behaviors in Python 3 shaped the SOAP and URL guards. First, security analyses and direct execution checks confirm that while Python's standard xml.etree.ElementTree disables external entity retrieval (preventing classic file-read XXE since Python 3.7.1), it still expands recursive internal entity definitions (*Billion Laughs*) unless blocked prior to parsing or replaced with defusedxml. Rejecting any raw payload matching <!\s*(DOCTYPE|ENTITY)\b before ET.fromstring() eliminates entity expansion with zero external dependencies. Second, Python's ipaddress.ip_address("100.64.0.1") (RFC 6598 Carrier-Grade NAT) returns is_private == False and is_global == False. Checking ip.is_global, explicitly rejecting 100.64.0.0/10, and unwrapping ip.ipv4_mapped addresses closes both CGNAT and IPv4-mapped IPv6 (::ffff:127.0.0.1) SSRF bypasses.
## Component 1: Environment Sync and ai.sh v16.4.0 Fixes
Save ai_env_sync.sh inside ${LOOP_AI_HOME:-$HOME/_}/ and source it at the bottom of ~/.bashrc (above the proot-distro login line) so ai.sh inherits your .bashrc paths, LLAMA_* tuning, and normalized boolean flags. Notice that .bashrc exports AI_CTX=4096 and AI_VIEWS=4; sourcing ai_env_sync.sh preserves those CLI defaults while wiring LLAMA_MAX_TOKENS=2048 into AI_PREDICT (2048 instead of 512) and letting ai_host.py raise ctx=8192 and predict=3072 per builder request.
```bash
#!/usr/bin/env bash
# Save as: ${LOOP_AI_HOME:-$HOME/_}/ai_env_sync.sh
# Source in ~/.bashrc after LOOP_* / LLAMA_* / AI_* exports.

export AI_HOME="${AI_HOME:-${LOOP_AI_HOME:-${HOME:-/root}/.ai}}"
export AI_STATE_DIR="${AI_STATE_DIR:-${LOOP_AI_STATE:-$AI_HOME/.ai-state}}"
export AI_CACHE_DIR="${AI_CACHE_DIR:-${LOOP_AI_CACHE:-$AI_STATE_DIR/cache}}"
export AI_LOG_DIR="${AI_LOG_DIR:-${LOOP_AI_LOGS:-$AI_STATE_DIR/logs}}"
export AI_RUN_DIR="${AI_RUN_DIR:-${LOOP_AI_TMP:-$AI_STATE_DIR/run}}"
export AI_SESSION_DIR="${AI_SESSION_DIR:-$AI_STATE_DIR/sessions}"
export AI_MODEL_DIR="${AI_MODEL_DIR:-${LLAMA_MODEL_DIR:-$AI_HOME/models}}"
export AI_LOCK_FILE="${AI_LOCK_FILE:-$AI_STATE_DIR/ai.lock}"
export AI_FILE_ROOT="${AI_FILE_ROOT:-$AI_HOME/files}"

if [[ -z "${LLAMA_CLI:-}" ]]; then
    if [[ -n "${LLAMA_BINARY:-}" && -x "$LLAMA_BINARY" ]]; then
        export LLAMA_CLI="$LLAMA_BINARY"
    elif [[ -n "${LLAMA_BIN_DIR:-}" && -x "$LLAMA_BIN_DIR/llama" ]]; then
        export LLAMA_CLI="$LLAMA_BIN_DIR/llama"
    elif command -v "${LLAMA_CMD:-llama}" >/dev/null 2>&1; then
        export LLAMA_CLI="$(command -v "${LLAMA_CMD:-llama}")"
    else
        export LLAMA_CLI="${HOME:-/root}/.local/bin/llama"
    fi
fi

export AI_CONTEXT="${AI_CONTEXT:-${AI_CTX:-${LLAMA_CTX:-4096}}}"
export AI_BATCH="${AI_BATCH:-${LLAMA_BATCH:-256}}"
export AI_UBATCH="${AI_UBATCH:-${LLAMA_UBATCH:-128}}"
export AI_PREDICT="${AI_PREDICT:-${LLAMA_MAX_TOKENS:-2048}}"
export AI_THREADS="${AI_THREADS:-${LLAMA_THREADS:-8}}"
export AI_GPU_LAYERS="${AI_GPU_LAYERS:-${LLAMA_GPU_LAYERS:-0}}"
export AI_TEMPERATURE="${AI_TEMPERATURE:-${AI_TEMP:-0.65}}"
export AI_TOP_K="${AI_TOP_K:-${LLAMA_TOP_K:-40}}"
export AI_TOP_P="${AI_TOP_P:-${LLAMA_TOP_P:-0.95}}"
export AI_TIMEOUT="${AI_TIMEOUT:-${LLAMA_API_TIMEOUT:-600}}"
export AI_VIEWS="${AI_VIEWS:-${AI_POVS:-4}}"

case "${AI_VERBOSE:-false}" in
    1|2|3|4|true|TRUE|yes) export AI_VERBOSE="true" ;;
    *)                     export AI_VERBOSE="false" ;;
esac
case "${AI_STREAM:-false}" in
    1|true|TRUE|yes)       export AI_STREAM="true" ;;
    *)                     export AI_STREAM="false" ;;
esac

```
Update file_index_record(), cmd_run(), and run_llama() inside ai.sh v16.4.0 with the functions below. Because ai.sh sets IFS=$'\n\t' globally, cmd_run() explicitly joins non-directive words with a space (IFS=' '), while exec_llama_safe() wraps non-TTY llama-cli invocations in a Python pty to prevent Linux 0-byte silent exits.
```bash
# 1. Replace file_index_record() in ai.sh v16.4.0 (adds flock safety)
file_index_record() {
    local action="$1" path="$2" hash="${3:-}" size="${4:-0}"
    local lock_file="${AI_LOCK_FILE:-$STATE_DIR/ai.lock}"
    init_file_index
    (
        if have flock; then flock -x 200; fi
        jq --arg ts "$(now_iso)" \
           --arg action "$action" \
           --arg path "$path" \
           --arg hash "$hash" \
           --argjson size "$size" \
           '.entries += [{"timestamp": $ts, "action": $action, "path": $path, "hash": $hash, "size": $size}]' \
           "$FILE_INDEX" > "${FILE_INDEX}.tmp" && mv "${FILE_INDEX}.tmp" "$FILE_INDEX"
    ) 200>"$lock_file"
    log_event "file_$action" "$path" >/dev/null
}

# 2. Replace cmd_run() in ai.sh v16.4.0 (supports @model/@ctx/@threads/@temp/@views/@predict)
cmd_run() {
    local -a rest=()
    local arg
    for arg in "$@"; do
        case "$arg" in
            @model=*)   AI_MODEL="${arg#@model=}" ;;
            @ctx=*)     AI_CONTEXT="${arg#@ctx=}" ;;
            @threads=*) AI_THREADS="${arg#@threads=}" ;;
            @temp=*)    AI_TEMPERATURE="${arg#@temp=}" ;;
            @views=*)   AI_VIEWS="${arg#@views=}" ;;
            @predict=*) AI_PREDICT="${arg#@predict=}" ;;
            @synth=*)   AI_SYNTHESIS="${arg#@synth=}" ;;
            *)          rest+=("$arg") ;;
        esac
    done
    local prompt=""
    if (( ${#rest[@]} > 0 )); then
        prompt="$(IFS=' '; printf '%s' "${rest[*]}")"
    fi
    if [[ -z "$prompt" ]]; then
        if [[ ! -t 0 ]]; then prompt="$(cat)"; else die "prompt required"; fi
    fi
    run_engine "$prompt"
}

# 3. Add exec_llama_safe() above run_llama(), and inside run_llama() replace both
#    `timeout "$AI_TIMEOUT" "${LLAMA_CMD[@]}" < /dev/null 2>"$stderr_file"` calls
#    with `exec_llama_safe "$stderr_file" "${LLAMA_CMD[@]}"`.
exec_llama_safe() {
    local stderr_file="$1"; shift
    if have python3 && [[ "$(basename "${1:-}")" != "llama-completion" ]]; then
        timeout "$AI_TIMEOUT" python3 - "$stderr_file" "$@" <<'PYEOF'
import os, pty, select, subprocess, sys, termios
stderr_path, *cmd = sys.argv[1:]
master, slave = pty.openpty()
try:
    attrs = termios.tcgetattr(slave)
    attrs[3] &= ~termios.ECHO
    termios.tcsetattr(slave, termios.TCSANOW, attrs)
except termios.error:
    pass
with open(stderr_path, "wb") as errf:
    proc = subprocess.Popen(cmd, stdin=slave, stdout=slave, stderr=errf, close_fds=True)
os.close(slave)
chunks = []
while True:
    r, _, _ = select.select([master], [], [], 0.25)
    if r:
        try:
            data = os.read(master, 4096)
        except OSError:
            break
        if not data:
            break
        chunks.append(data)
    elif proc.poll() is not None:
        break
os.close(master)
rc = proc.wait()
sys.stdout.buffer.write(b"".join(chunks).replace(b"\r\n", b"\n"))
sys.exit(rc)
PYEOF
    elif have timeout; then
        timeout "$AI_TIMEOUT" "$@" < /dev/null 2>"$stderr_file"
    else
        "$@" < /dev/null 2>"$stderr_file"
    fi
}

```
## Component 2: Zero-Dependency Host Bridge (ai_host.py)
Save ai_host.py alongside builder.html in $LOOP_AI_HOME. It relies strictly on the Python 3 standard library, initializes a 0600 authentication token in $AI_STATE_DIR/host.token, shares $FILE_ROOT and $OBJECT_DIR with ai.sh under fcntl.flock, inspects llama-completion / llama-cli --help output dynamically for flag compatibility, exposes SOAP 1.1/1.2 plus dual-binding WSDL 1.1, and pins resolved public IPs on every HTTP redirect.
```python
#!/usr/bin/env python3
"""
ai_host.py — Zero-dependency Host Bridge for ai.sh v16.4.0 / llama-cli / WebKit Single-File Builder.
"""

import argparse
import fcntl
import hashlib
import hmac
import http.client
import http.server
import ipaddress
import json
import mimetypes
import os
import pty
import re
import secrets
import select
import shutil
import socket
import socketserver
import subprocess
import sys
import tempfile
import termios
import threading
import time
import urllib.parse
import urllib.request
import xml.etree.ElementTree as ET
from datetime import datetime, timezone
from xml.sax.saxutils import escape as xml_escape

HOME_DIR = os.environ.get("HOME", "/root")
AI_HOME = os.environ.get("AI_HOME") or os.environ.get("LOOP_AI_HOME") or os.path.join(HOME_DIR, ".ai")
STATE_DIR = os.environ.get("AI_STATE_DIR") or os.environ.get("LOOP_AI_STATE") or os.path.join(AI_HOME, ".ai-state")
DB_DIR = os.environ.get("AI_DB", os.path.join(STATE_DIR, "db"))
OBJECT_DIR = os.environ.get("AI_OBJECTS", os.path.join(DB_DIR, "objects"))
MODEL_DIR = os.environ.get("AI_MODEL_DIR") or os.environ.get("LLAMA_MODEL_DIR") or os.path.join(AI_HOME, "models")
FILE_ROOT = os.path.realpath(os.environ.get("AI_FILE_ROOT", os.path.join(AI_HOME, "files")))
FILE_INDEX = os.path.join(DB_DIR, "file_index.json")
LOCK_FILE = os.environ.get("AI_LOCK_FILE", os.path.join(STATE_DIR, "ai.lock"))
TOKEN_FILE = os.path.join(STATE_DIR, "host.token")

AI_SH_PATH = os.environ.get("AI_SH", os.path.join(AI_HOME, "ai.sh"))
LLAMA_CLI = os.environ.get("LLAMA_CLI") or os.environ.get("LLAMA_BINARY") or os.path.join(HOME_DIR, ".local/bin/llama")
LLAMA_COMPLETION = os.environ.get("LLAMA_COMPLETION", shutil.which("llama-completion") or "")
LLAMA_SERVER_URL = os.environ.get("LLAMA_SERVER_URL", "")

HOST_BIND = os.environ.get("LLAMA_API_HOST", "127.0.0.1")
HOST_PORT = int(os.environ.get("LLAMA_API_PORT", "8080"))
ALLOWED_ORIGINS = [o.strip() for o in os.environ.get("AI_CORS_ORIGINS", "").split(",") if o.strip()]

DEFAULT_CTX = int(os.environ.get("AI_CONTEXT") or os.environ.get("LLAMA_CTX") or "8192")
DEFAULT_PREDICT = int(os.environ.get("AI_PREDICT") or os.environ.get("LLAMA_MAX_TOKENS") or "3072")
DEFAULT_THREADS = int(os.environ.get("AI_THREADS") or os.environ.get("LLAMA_THREADS") or "8")
DEFAULT_TEMP = float(os.environ.get("AI_TEMPERATURE") or os.environ.get("LLAMA_TEMP") or "0.45")
DEFAULT_TIMEOUT = int(os.environ.get("AI_TIMEOUT") or os.environ.get("LLAMA_API_TIMEOUT") or "600")

MAX_SOAP_BYTES = 512 * 1024
MAX_JSON_BYTES = 4 * 1024 * 1024
MAX_FETCH_BYTES = 1024 * 1024
MAX_FILE_BYTES = 8 * 1024 * 1024

SOAP11_ENV_NS = "http://schemas.xmlsoap.org/soap/envelope/"
SOAP12_ENV_NS = "http://www.w3.org/2003/05/soap-envelope"
SERVICE_NS = "urn:local:ai:builder:v1"

DOCTYPE_OR_ENTITY_RE = re.compile(rb"<!\s*(DOCTYPE|ENTITY)\b", re.IGNORECASE)
ANSI_ESCAPE_RE = re.compile(r"\x1b\[[0-9;?]*[ -/]*[@-~]")
CGNAT_NET = ipaddress.ip_network("100.64.0.0/10")

BUILDER_HTML_PATH = os.environ.get(
    "AI_BUILDER_HTML",
    os.path.join(os.path.dirname(os.path.abspath(__file__)), "builder.html"),
)

HOST_TOKEN = ""


def ensure_dirs():
    for d in (AI_HOME, STATE_DIR, DB_DIR, OBJECT_DIR, MODEL_DIR, FILE_ROOT):
        os.makedirs(d, exist_ok=True)
    if not os.path.exists(FILE_INDEX):
        with open(FILE_INDEX, "w", encoding="utf-8") as f:
            f.write('{"entries":[]}\n')


def load_or_create_token() -> str:
    env_tok = os.environ.get("AI_HOST_TOKEN", "").strip()
    if env_tok:
        return env_tok
    if os.path.exists(TOKEN_FILE):
        with open(TOKEN_FILE, "r", encoding="utf-8") as f:
            tok = f.read().strip()
            if len(tok) >= 32:
                return tok
    tok = secrets.token_hex(24)
    fd = os.open(TOKEN_FILE, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
    with os.fdopen(fd, "w", encoding="utf-8") as f:
        f.write(tok + "\n")
    return tok


def now_iso() -> str:
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def is_valid_gguf(path: str) -> bool:
    if not path or not os.path.isfile(path) or os.path.getsize(path) < 4:
        return False
    try:
        with open(path, "rb") as f:
            return f.read(4) == b"GGUF"
    except OSError:
        return False


def resolve_gguf_model(explicit_path: str = "") -> str:
    candidates = []
    for p in (
        explicit_path,
        os.environ.get("AI_MODEL_PATH", ""),
        os.path.join(MODEL_DIR, os.environ.get("AI_PRIMARY_FILE", "qwen2.5-coder-3b-instruct-q4_k_m.gguf")),
        os.environ.get("AI_FALLBACK_PATH", ""),
        os.path.join(MODEL_DIR, os.environ.get("AI_FALLBACK_FILE", "qwen2.5-1.5b-instruct-q4_k_m.gguf")),
    ):
        if p:
            candidates.append(p)
    for root in (MODEL_DIR, os.path.join(HOME_DIR, ".cache/huggingface/hub")):
        if os.path.isdir(root):
            for dirpath, _, filenames in os.walk(root):
                for fn in sorted(filenames):
                    if fn.lower().endswith(".gguf"):
                        candidates.append(os.path.join(dirpath, fn))
    for cand in candidates:
        if is_valid_gguf(cand):
            return cand
    return ""


def resolve_sandbox_path(rel_path: str) -> str:
    cleaned = urllib.parse.unquote(rel_path).lstrip("/")
    if not cleaned or cleaned in (".", ".."):
        raise ValueError("Invalid path")
    joined = os.path.normpath(os.path.join(FILE_ROOT, cleaned))
    real_target = os.path.realpath(joined)
    if not real_target.startswith(FILE_ROOT + os.sep):
        raise PermissionError("Path escapes FILE_ROOT sandbox")
    return real_target


def write_ledger_event(event_type: str, payload: str) -> str:
    ts = now_iso()
    h = sha256_bytes(f"{ts}|{event_type}|{payload}".encode("utf-8"))
    obj_path = os.path.join(OBJECT_DIR, f"{h}.json")
    doc = {"hash": h, "timestamp": ts, "type": event_type, "payload": payload}
    tmp = obj_path + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(doc, f, separators=(",", ":"))
    os.replace(tmp, obj_path)
    return h


def write_ledger_artifact(kind: str, content: str, parent: str = "") -> str:
    raw = content.encode("utf-8")
    h = sha256_bytes(raw)
    txt_path = os.path.join(OBJECT_DIR, f"{h}.txt")
    meta_path = os.path.join(OBJECT_DIR, f"{h}.json")
    if not os.path.exists(txt_path):
        with open(txt_path, "wb") as f:
            f.write(raw + b"\n")
    meta = {
        "hash": h,
        "kind": kind,
        "parent": parent,
        "created": now_iso(),
        "file": txt_path,
    }
    tmp = meta_path + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(meta, f, separators=(",", ":"))
    os.replace(tmp, meta_path)
    return h


def record_file_action(action: str, abs_path: str, file_hash: str, size: int):
    with open(LOCK_FILE, "a+", encoding="utf-8") as lk:
        fcntl.flock(lk.fileno(), fcntl.LOCK_EX)
        try:
            try:
                with open(FILE_INDEX, "r", encoding="utf-8") as f:
                    data = json.load(f)
            except (FileNotFoundError, json.JSONDecodeError):
                data = {"entries": []}
            data.setdefault("entries", []).append({
                "timestamp": now_iso(),
                "action": action,
                "path": abs_path,
                "hash": file_hash,
                "size": size,
            })
            tmp = FILE_INDEX + ".tmp"
            with open(tmp, "w", encoding="utf-8") as f:
                json.dump(data, f, indent=2)
            os.replace(tmp, FILE_INDEX)
            write_ledger_event(f"file_{action}", abs_path)
        finally:
            fcntl.flock(lk.fileno(), fcntl.LOCK_UN)


def crud_list() -> list:
    items = []
    for dirpath, _, filenames in os.walk(FILE_ROOT):
        for fn in sorted(filenames):
            full = os.path.realpath(os.path.join(dirpath, fn))
            if not full.startswith(FILE_ROOT + os.sep):
                continue
            st = os.stat(full)
            rel = os.path.relpath(full, FILE_ROOT).replace(os.sep, "/")
            items.append({
                "path": rel,
                "size": st.st_size,
                "modified": datetime.fromtimestamp(st.st_mtime, tz=timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
            })
    items.sort(key=lambda x: x["path"])
    return items


def crud_read(rel_path: str) -> bytes:
    target = resolve_sandbox_path(rel_path)
    if not os.path.isfile(target):
        raise FileNotFoundError(rel_path)
    with open(target, "rb") as f:
        return f.read()


def crud_write(rel_path: str, content: bytes, mode: str = "write") -> dict:
    if len(content) > MAX_FILE_BYTES:
        raise ValueError("File exceeds MAX_FILE_BYTES")
    target = resolve_sandbox_path(rel_path)
    os.makedirs(os.path.dirname(target), exist_ok=True)
    if mode == "create" and os.path.exists(target):
        raise FileExistsError(rel_path)
    if mode == "append":
        with open(target, "ab") as f:
            f.write(content)
        with open(target, "rb") as f:
            final_bytes = f.read()
    else:
        tmp = target + f".tmp.{os.getpid()}"
        with open(tmp, "wb") as f:
            f.write(content)
        os.replace(tmp, target)
        final_bytes = content
    h = sha256_bytes(final_bytes)
    record_file_action(mode, target, h, len(final_bytes))
    rel = os.path.relpath(target, FILE_ROOT).replace(os.sep, "/")
    return {"path": rel, "hash": h, "size": len(final_bytes), "action": mode}


def crud_delete(rel_path: str) -> dict:
    target = resolve_sandbox_path(rel_path)
    if not os.path.exists(target):
        raise FileNotFoundError(rel_path)
    if os.path.isdir(target):
        shutil.rmtree(target)
    else:
        os.remove(target)
    record_file_action("delete", target, "", 0)
    return {"path": rel_path, "action": "delete"}


def is_safe_public_ip(ip_str: str) -> bool:
    ip = ipaddress.ip_address(ip_str)
    if isinstance(ip, ipaddress.IPv6Address) and ip.ipv4_mapped:
        ip = ip.ipv4_mapped
    if isinstance(ip, ipaddress.IPv4Address) and ip in CGNAT_NET:
        return False
    return (
        ip.is_global
        and not ip.is_private
        and not ip.is_loopback
        and not ip.is_link_local
        and not ip.is_multicast
        and not ip.is_reserved
        and not ip.is_unspecified
    )


def resolve_and_validate_host(host: str, port: int) -> str:
    if not host:
        raise ValueError("Empty hostname")
    try:
        infos = socket.getaddrinfo(host, port, type=socket.SOCK_STREAM)
    except socket.gaierror as exc:
        raise ValueError(f"DNS lookup failed for {host}: {exc}") from exc
    if not infos:
        raise ValueError(f"No addresses resolved for {host}")
    ips = []
    for _, _, _, _, sockaddr in infos:
        ip_str = sockaddr[0].split("%")[0]
        if not is_safe_public_ip(ip_str):
            raise PermissionError(f"Blocked non-public target IP {ip_str} for {host}")
        ips.append(ip_str)
    return ips[0]


class PinnedHTTPConnection(http.client.HTTPConnection):
    def connect(self):
        ip = resolve_and_validate_host(self.host, self.port)
        self.sock = socket.create_connection((ip, self.port), self.timeout)


class PinnedHTTPSConnection(http.client.HTTPSConnection):
    def connect(self):
        ip = resolve_and_validate_host(self.host, self.port)
        raw_sock = socket.create_connection((ip, self.port), self.timeout)
        self.sock = self._context.wrap_socket(raw_sock, server_hostname=self.host)


def fetch_safe_url(raw_url: str, max_redirects: int = 4) -> dict:
    current = raw_url.strip()
    for _ in range(max_redirects + 1):
        parsed = urllib.parse.urlparse(current)
        if parsed.scheme not in ("http", "https"):
            raise PermissionError(f"Disallowed URL scheme: {parsed.scheme}")
        if not parsed.hostname:
            raise ValueError("Missing hostname")
        port = parsed.port or (443 if parsed.scheme == "https" else 80)
        path_q = parsed.path or "/"
        if parsed.query:
            path_q += "?" + parsed.query
        conn_cls = PinnedHTTPSConnection if parsed.scheme == "https" else PinnedHTTPConnection
        conn = conn_cls(parsed.hostname, port=port, timeout=15)
        try:
            conn.request(
                "GET",
                path_q,
                headers={
                    "Host": parsed.netloc,
                    "User-Agent": "LocalAI-SingleFileBuilder/1.0",
                    "Accept": "text/html,application/json,application/xml,text/plain,*/*;q=0.8",
                },
            )
            resp = conn.getresponse()
            if resp.status in (301, 302, 303, 307, 308):
                loc = resp.getheader("Location")
                if not loc:
                    raise ValueError("Redirect missing Location header")
                current = urllib.parse.urljoin(current, loc)
                continue
            raw_data = resp.read(MAX_FETCH_BYTES + 1)
            truncated = len(raw_data) > MAX_FETCH_BYTES
            if truncated:
                raw_data = raw_data[:MAX_FETCH_BYTES]
            ct = resp.getheader("Content-Type", "application/octet-stream")
            text = raw_data.decode("utf-8", errors="replace")
            return {
                "url": raw_url,
                "final_url": current,
                "status": resp.status,
                "content_type": ct,
                "sha256": sha256_bytes(raw_data),
                "truncated": truncated,
                "body": text,
            }
        finally:
            conn.close()
    raise ValueError("Exceeded maximum redirect hops")


def build_chatml_prompt(prompt: str, system_prompt: str = "") -> str:
    sys_msg = system_prompt or (
        "You are an expert HTML5 single-file engineer. Output clean, self-contained, "
        "WebKit-safe code without placeholders."
    )
    return (
        f"<|im_start|>system\n{sys_msg}<|im_end|>\n"
        f"<|im_start|>user\n{prompt}<|im_end|>\n"
        f"<|im_start|>assistant\n"
    )


def llama_server_healthy() -> bool:
    if not LLAMA_SERVER_URL:
        return False
    try:
        req = urllib.request.Request(LLAMA_SERVER_URL.rstrip("/") + "/health", method="GET")
        with urllib.request.urlopen(req, timeout=2) as r:
            return r.status == 200
    except Exception:
        return False


def binary_help_text(bin_path: str, subcmd: str = "") -> str:
    if not bin_path or not os.path.isfile(bin_path) or not os.access(bin_path, os.X_OK):
        return ""
    attempts = [[bin_path, subcmd, "--help"]] if subcmd else []
    attempts.append([bin_path, "--help"])
    for args in attempts:
        try:
            res = subprocess.run(args, capture_output=True, text=True, timeout=5)
            out = (res.stdout or "") + "\n" + (res.stderr or "")
            if "--model" in out or "-m" in out:
                return out
        except Exception:
            pass
    return ""


def supports_flag(help_txt: str, flag: str) -> bool:
    return bool(re.search(rf"(^|\s){re.escape(flag)}([=\s,]|$)", help_txt, re.MULTILINE))


def stream_llama_tokens(
    prompt: str,
    system_prompt: str = "",
    ctx: int = DEFAULT_CTX,
    predict: int = DEFAULT_PREDICT,
    temp: float = DEFAULT_TEMP,
    mode: str = "direct",
    views: int = 1,
    cancel_event: threading.Event = None,
):
    t0 = time.monotonic()

    if mode == "orchestrated" and os.path.isfile(AI_SH_PATH):
        yield ("meta", {"backend": "ai.sh", "views": views, "ctx": ctx, "predict": predict})
        env = os.environ.copy()
        env.update({
            "AI_CONTEXT": str(ctx),
            "AI_PREDICT": str(predict),
            "AI_TEMPERATURE": str(temp),
            "AI_VIEWS": str(max(1, min(8, views))),
            "AI_SYNTHESIS": "true" if views > 1 else "false",
            "LLAMA_CLI": LLAMA_CLI,
            "AI_HOME": AI_HOME,
            "AI_STATE_DIR": STATE_DIR,
            "AI_MODEL_DIR": MODEL_DIR,
        })
        proc = subprocess.Popen(
            ["bash", AI_SH_PATH, "run", prompt],
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True,
            env=env,
        )
        full_out = []
        assert proc.stdout is not None
        for line in proc.stdout:
            if cancel_event and cancel_event.is_set():
                proc.kill()
                return
            clean = ANSI_ESCAPE_RE.sub("", line)
            if clean.startswith("[AI]") or clean.startswith("[OK]") or clean.startswith("[WARN]"):
                yield ("status", {"message": clean.strip()})
                continue
            full_out.append(clean)
            yield ("token", {"text": clean})
        rc = proc.wait()
        err = proc.stderr.read() if proc.stderr else ""
        if rc != 0:
            yield ("error", {"message": f"ai.sh exited {rc}: {err.strip()}"})
            return
        text = "".join(full_out).strip()
        art_hash = write_ledger_artifact("html5_builder", text)
        yield ("done", {"hash": art_hash, "elapsed_ms": int((time.monotonic() - t0) * 1000), "text": text})
        return

    if llama_server_healthy():
        url = LLAMA_SERVER_URL.rstrip("/") + "/v1/chat/completions"
        payload = json.dumps({
            "model": "local-model",
            "messages": [
                {"role": "system", "content": system_prompt or "Output clean self-contained HTML5."},
                {"role": "user", "content": prompt},
            ],
            "max_tokens": predict,
            "temperature": temp,
            "stream": True,
        }).encode("utf-8")
        yield ("meta", {"backend": "llama-server", "url": LLAMA_SERVER_URL, "ctx": ctx, "predict": predict})
        req = urllib.request.Request(url, data=payload, headers={"Content-Type": "application/json"}, method="POST")
        chunks = []
        with urllib.request.urlopen(req, timeout=DEFAULT_TIMEOUT) as resp:
            for raw_line in resp:
                if cancel_event and cancel_event.is_set():
                    return
                line = raw_line.decode("utf-8", errors="replace").strip()
                if not line.startswith("data:"):
                    continue
                body = line[5:].strip()
                if body == "[DONE]":
                    break
                try:
                    ev = json.loads(body)
                    delta = ev["choices"][0]["delta"].get("content", "")
                    if delta:
                        chunks.append(delta)
                        yield ("token", {"text": delta})
                except (KeyError, IndexError, json.JSONDecodeError):
                    pass
        text = "".join(chunks)
        art_hash = write_ledger_artifact("html5_builder", text)
        yield ("done", {"hash": art_hash, "elapsed_ms": int((time.monotonic() - t0) * 1000), "text": text})
        return

    model_path = resolve_gguf_model()
    if not model_path:
        yield ("error", {"message": f"No valid GGUF model found in {MODEL_DIR}"})
        return

    full_prompt = build_chatml_prompt(prompt, system_prompt)
    prompt_tmp = tempfile.NamedTemporaryFile("w", encoding="utf-8", dir=STATE_DIR, prefix="prompt_", delete=False)
    try:
        prompt_tmp.write(full_prompt)
        prompt_tmp.close()

        use_completion = bool(
            LLAMA_COMPLETION and os.path.isfile(LLAMA_COMPLETION) and os.access(LLAMA_COMPLETION, os.X_OK)
        )
        if use_completion:
            help_txt = binary_help_text(LLAMA_COMPLETION)
            cmd = [LLAMA_COMPLETION, "--model", model_path, "-c", str(ctx), "-n", str(predict), "-t", str(DEFAULT_THREADS), "--temp", str(temp)]
            if supports_flag(help_txt, "-no-cnv"):
                cmd.append("-no-cnv")
            if supports_flag(help_txt, "--no-display-prompt"):
                cmd.append("--no-display-prompt")
            cmd += ["-f", prompt_tmp.name] if supports_flag(help_txt, "-f") else ["-p", full_prompt]
            yield ("meta", {"backend": "llama-completion", "model": os.path.basename(model_path), "ctx": ctx})
            proc = subprocess.Popen(cmd, stdin=subprocess.DEVNULL, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
            chunks = []
            assert proc.stdout is not None
            while True:
                if cancel_event and cancel_event.is_set():
                    proc.kill()
                    return
                buf = proc.stdout.read(256)
                if not buf:
                    break
                s = buf.decode("utf-8", errors="replace")
                chunks.append(s)
                yield ("token", {"text": s})
            rc = proc.wait()
            if rc != 0:
                err = (proc.stderr.read() if proc.stderr else b"").decode("utf-8", errors="replace")
                yield ("error", {"message": f"llama-completion exit {rc}: {err.strip()}"})
                return
            text = "".join(chunks)
        else:
            if not (os.path.isfile(LLAMA_CLI) and os.access(LLAMA_CLI, os.X_OK)):
                yield ("error", {"message": f"llama-cli not executable at {LLAMA_CLI}"})
                return
            uses_cli_sub = subprocess.run([LLAMA_CLI, "cli", "--help"], capture_output=True).returncode == 0
            help_txt = binary_help_text(LLAMA_CLI, "cli" if uses_cli_sub else "")
            cmd = [LLAMA_CLI] + (["cli"] if uses_cli_sub else [])
            cmd += ["--model", model_path, "-c", str(ctx), "-n", str(predict), "-t", str(DEFAULT_THREADS), "--temp", str(temp)]
            if supports_flag(help_txt, "--single-turn"):
                cmd.append("--single-turn")
            elif supports_flag(help_txt, "-st"):
                cmd.append("-st")
            if supports_flag(help_txt, "--no-display-prompt"):
                cmd.append("--no-display-prompt")
            if supports_flag(help_txt, "--simple-io"):
                cmd.append("--simple-io")
            if supports_flag(help_txt, "--file") or supports_flag(help_txt, "-f"):
                cmd += ["-f", prompt_tmp.name]
            else:
                cmd += ["-p", full_prompt]

            yield ("meta", {"backend": "llama-cli-pty", "model": os.path.basename(model_path), "ctx": ctx})
            master_fd, slave_fd = pty.openpty()
            try:
                attrs = termios.tcgetattr(slave_fd)
                attrs[3] &= ~termios.ECHO
                termios.tcsetattr(slave_fd, termios.TCSANOW, attrs)
            except termios.error:
                pass

            err_tmp = tempfile.NamedTemporaryFile("wb+", dir=STATE_DIR, prefix="llama_err_", delete=False)
            proc = subprocess.Popen(cmd, stdin=slave_fd, stdout=slave_fd, stderr=err_tmp, close_fds=True)
            os.close(slave_fd)
            chunks = []
            try:
                while True:
                    if cancel_event and cancel_event.is_set():
                        proc.kill()
                        break
                    r, _, _ = select.select([master_fd], [], [], 0.25)
                    if r:
                        try:
                            data = os.read(master_fd, 1024)
                        except OSError:
                            break
                        if not data:
                            break
                        s = ANSI_ESCAPE_RE.sub("", data.decode("utf-8", errors="replace")).replace("\r\n", "\n")
                        if "[ Prompt:" in s or s.strip() == "Exiting...":
                            continue
                        chunks.append(s)
                        yield ("token", {"text": s})
                    elif proc.poll() is not None:
                        break
                rc = proc.wait()
                err_tmp.seek(0)
                err_msg = err_tmp.read().decode("utf-8", errors="replace")
            finally:
                os.close(master_fd)
                err_tmp.close()
                if os.path.exists(err_tmp.name):
                    os.unlink(err_tmp.name)

            if rc != 0:
                yield ("error", {"message": f"llama-cli exit {rc}: {err_msg.strip()}"})
                return
            text = "".join(chunks)

        art_hash = write_ledger_artifact("html5_builder", text)
        yield ("done", {"hash": art_hash, "elapsed_ms": int((time.monotonic() - t0) * 1000), "text": text})
    finally:
        if os.path.exists(prompt_tmp.name):
            os.unlink(prompt_tmp.name)


def build_wsdl() -> str:
    endpoint = f"http://{HOST_BIND}:{HOST_PORT}/soap"
    return f"""<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://schemas.xmlsoap.org/wsdl/"
             xmlns:tns="{SERVICE_NS}"
             xmlns:xsd="http://www.w3.org/2001/XMLSchema"
             xmlns:soap="http://schemas.xmlsoap.org/wsdl/soap/"
             xmlns:soap12="http://schemas.xmlsoap.org/wsdl/soap12/"
             targetNamespace="{SERVICE_NS}"
             name="LocalAIBuilderService">
  <types>
    <xsd:schema targetNamespace="{SERVICE_NS}">
      <xsd:element name="GetStatus"><xsd:complexType/></xsd:element>
      <xsd:element name="GetStatusResponse"><xsd:complexType><xsd:sequence>
        <xsd:element name="status" type="xsd:string"/>
        <xsd:element name="model" type="xsd:string"/>
        <xsd:element name="fileCount" type="xsd:int"/>
      </xsd:sequence></xsd:complexType></xsd:element>
      <xsd:element name="CrudFile"><xsd:complexType><xsd:sequence>
        <xsd:element name="action" type="xsd:string"/>
        <xsd:element name="path" type="xsd:string"/>
        <xsd:element name="content" type="xsd:string" minOccurs="0"/>
      </xsd:sequence></xsd:complexType></xsd:element>
      <xsd:element name="CrudFileResponse"><xsd:complexType><xsd:sequence>
        <xsd:element name="resultJson" type="xsd:string"/>
      </xsd:sequence></xsd:complexType></xsd:element>
      <xsd:element name="FetchUrl"><xsd:complexType><xsd:sequence>
        <xsd:element name="url" type="xsd:string"/>
      </xsd:sequence></xsd:complexType></xsd:element>
      <xsd:element name="FetchUrlResponse"><xsd:complexType><xsd:sequence>
        <xsd:element name="status" type="xsd:int"/>
        <xsd:element name="sha256" type="xsd:string"/>
        <xsd:element name="body" type="xsd:string"/>
      </xsd:sequence></xsd:complexType></xsd:element>
      <xsd:element name="GenerateSingleFile"><xsd:complexType><xsd:sequence>
        <xsd:element name="prompt" type="xsd:string"/>
        <xsd:element name="saveAs" type="xsd:string" minOccurs="0"/>
      </xsd:sequence></xsd:complexType></xsd:element>
      <xsd:element name="GenerateSingleFileResponse"><xsd:complexType><xsd:sequence>
        <xsd:element name="hash" type="xsd:string"/>
        <xsd:element name="html" type="xsd:string"/>
      </xsd:sequence></xsd:complexType></xsd:element>
    </xsd:schema>
  </types>
  <message name="GetStatusIn"><part name="parameters" element="tns:GetStatus"/></message>
  <message name="GetStatusOut"><part name="parameters" element="tns:GetStatusResponse"/></message>
  <message name="CrudFileIn"><part name="parameters" element="tns:CrudFile"/></message>
  <message name="CrudFileOut"><part name="parameters" element="tns:CrudFileResponse"/></message>
  <message name="FetchUrlIn"><part name="parameters" element="tns:FetchUrl"/></message>
  <message name="FetchUrlOut"><part name="parameters" element="tns:FetchUrlResponse"/></message>
  <message name="GenerateSingleFileIn"><part name="parameters" element="tns:GenerateSingleFile"/></message>
  <message name="GenerateSingleFileOut"><part name="parameters" element="tns:GenerateSingleFileResponse"/></message>
  <portType name="LocalAIBuilderPortType">
    <operation name="GetStatus"><input message="tns:GetStatusIn"/><output message="tns:GetStatusOut"/></operation>
    <operation name="CrudFile"><input message="tns:CrudFileIn"/><output message="tns:CrudFileOut"/></operation>
    <operation name="FetchUrl"><input message="tns:FetchUrlIn"/><output message="tns:FetchUrlOut"/></operation>
    <operation name="GenerateSingleFile"><input message="tns:GenerateSingleFileIn"/><output message="tns:GenerateSingleFileOut"/></operation>
  </portType>
  <binding name="LocalAIBuilderSoap11" type="tns:LocalAIBuilderPortType">
    <soap:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    <operation name="GetStatus"><soap:operation soapAction="{SERVICE_NS}/GetStatus"/><input><soap:body use="literal"/></input><output><soap:body use="literal"/></output></operation>
    <operation name="CrudFile"><soap:operation soapAction="{SERVICE_NS}/CrudFile"/><input><soap:body use="literal"/></input><output><soap:body use="literal"/></output></operation>
    <operation name="FetchUrl"><soap:operation soapAction="{SERVICE_NS}/FetchUrl"/><input><soap:body use="literal"/></input><output><soap:body use="literal"/></output></operation>
    <operation name="GenerateSingleFile"><soap:operation soapAction="{SERVICE_NS}/GenerateSingleFile"/><input><soap:body use="literal"/></input><output><soap:body use="literal"/></output></operation>
  </binding>
  <binding name="LocalAIBuilderSoap12" type="tns:LocalAIBuilderPortType">
    <soap12:binding style="document" transport="http://schemas.xmlsoap.org/soap/http"/>
    <operation name="GetStatus"><soap12:operation soapAction="{SERVICE_NS}/GetStatus"/><input><soap12:body use="literal"/></input><output><soap12:body use="literal"/></output></operation>
    <operation name="CrudFile"><soap12:operation soapAction="{SERVICE_NS}/CrudFile"/><input><soap12:body use="literal"/></input><output><soap12:body use="literal"/></output></operation>
    <operation name="FetchUrl"><soap12:operation soapAction="{SERVICE_NS}/FetchUrl"/><input><soap12:body use="literal"/></input><output><soap12:body use="literal"/></output></operation>
    <operation name="GenerateSingleFile"><soap12:operation soapAction="{SERVICE_NS}/GenerateSingleFile"/><input><soap12:body use="literal"/></input><output><soap12:body use="literal"/></output></operation>
  </binding>
  <service name="LocalAIBuilderService">
    <port name="Soap11Port" binding="tns:LocalAIBuilderSoap11"><soap:address location="{endpoint}"/></port>
    <port name="Soap12Port" binding="tns:LocalAIBuilderSoap12"><soap12:address location="{endpoint}"/></port>
  </service>
</definitions>
"""


def soap_envelope(version: str, inner_xml: str) -> bytes:
    ns = SOAP12_ENV_NS if version == "1.2" else SOAP11_ENV_NS
    doc = (
        f'<?xml version="1.0" encoding="UTF-8"?>'
        f'<soap:Envelope xmlns:soap="{ns}" xmlns:tns="{SERVICE_NS}">'
        f'<soap:Body>{inner_xml}</soap:Body>'
        f'</soap:Envelope>'
    )
    return doc.encode("utf-8")


def soap_fault(version: str, is_client: bool, reason: str, detail: str = "") -> tuple:
    safe_reason = xml_escape(reason)
    safe_detail = xml_escape(detail)
    if version == "1.2":
        code = "soap:Sender" if is_client else "soap:Receiver"
        det = f"<soap:Detail><tns:Message>{safe_detail}</tns:Message></soap:Detail>" if detail else ""
        body = (
            f"<soap:Fault>"
            f"<soap:Code><soap:Value>{code}</soap:Value></soap:Code>"
            f'<soap:Reason><soap:Text xml:lang="en">{safe_reason}</soap:Text></soap:Reason>'
            f"{det}</soap:Fault>"
        )
        return (400 if is_client else 500, "application/soap+xml; charset=utf-8", soap_envelope("1.2", body))
    code = "soap:Client" if is_client else "soap:Server"
    det = f"<detail><message>{safe_detail}</message></detail>" if detail else ""
    body = f"<soap:Fault><faultcode>{code}</faultcode><faultstring>{safe_reason}</faultstring>{det}</soap:Fault>"
    return (500, "text/xml; charset=utf-8", soap_envelope("1.1", body))


def parse_soap_request(raw_body: bytes, content_type: str, soap_action_hdr: str) -> tuple:
    if len(raw_body) > MAX_SOAP_BYTES:
        return soap_fault("1.2" if "soap+xml" in content_type else "1.1", True, "SOAP payload too large")
    if DOCTYPE_OR_ENTITY_RE.search(raw_body):
        return soap_fault("1.2" if "soap+xml" in content_type else "1.1", True, "DOCTYPE and ENTITY declarations are forbidden")

    try:
        root = ET.fromstring(raw_body)
    except ET.ParseError as exc:
        return soap_fault("1.2" if "soap+xml" in content_type else "1.1", True, f"Malformed XML: {exc}")

    if root.tag == f"{{{SOAP11_ENV_NS}}}Envelope":
        ver, env_ns, resp_ct = "1.1", SOAP11_ENV_NS, "text/xml; charset=utf-8"
    elif root.tag == f"{{{SOAP12_ENV_NS}}}Envelope":
        ver, env_ns, resp_ct = "1.2", SOAP12_ENV_NS, "application/soap+xml; charset=utf-8"
    else:
        return soap_fault("1.1", True, f"Unsupported SOAP Envelope namespace: {root.tag}")

    body_el = root.find(f"{{{env_ns}}}Body")
    if body_el is None or len(body_el) == 0:
        return soap_fault(ver, True, "Missing SOAP Body operation element")

    op_el = body_el[0]
    op_name = op_el.tag.split("}", 1)[-1]
    params = {child.tag.split("}", 1)[-1]: (child.text or "") for child in op_el}

    action_hint = soap_action_hdr.strip('" ') if ver == "1.1" else ""
    if ver == "1.2" and "action=" in content_type:
        m = re.search(r'action="?([^";]+)"?', content_type)
        if m:
            action_hint = m.group(1)
    if action_hint and not action_hint.endswith(op_name):
        return soap_fault(ver, True, f"Action mismatch: header {action_hint} vs body {op_name}")

    try:
        if op_name == "GetStatus":
            model = os.path.basename(resolve_gguf_model() or "NONE")
            files = crud_list()
            inner = (
                f"<tns:GetStatusResponse>"
                f"<tns:status>ok</tns:status>"
                f"<tns:model>{xml_escape(model)}</tns:model>"
                f"<tns:fileCount>{len(files)}</tns:fileCount>"
                f"</tns:GetStatusResponse>"
            )
            return (200, resp_ct, soap_envelope(ver, inner))

        if op_name == "CrudFile":
            act = params.get("action", "").lower()
            path = params.get("path", "")
            content = params.get("content", "")
            if act == "list":
                res_obj = crud_list()
            elif act == "read":
                res_obj = {"path": path, "content": crud_read(path).decode("utf-8", errors="replace")}
            elif act in ("create", "write", "append"):
                res_obj = crud_write(path, content.encode("utf-8"), mode=act)
            elif act == "delete":
                res_obj = crud_delete(path)
            else:
                return soap_fault(ver, True, f"Unknown CrudFile action: {act}")
            inner = f"<tns:CrudFileResponse><tns:resultJson>{xml_escape(json.dumps(res_obj))}</tns:resultJson></tns:CrudFileResponse>"
            return (200, resp_ct, soap_envelope(ver, inner))

        if op_name == "FetchUrl":
            res = fetch_safe_url(params.get("url", ""))
            inner = (
                f"<tns:FetchUrlResponse>"
                f"<tns:status>{res['status']}</tns:status>"
                f"<tns:sha256>{xml_escape(res['sha256'])}</tns:sha256>"
                f"<tns:body>{xml_escape(res['body'])}</tns:body>"
                f"</tns:FetchUrlResponse>"
            )
            return (200, resp_ct, soap_envelope(ver, inner))

        if op_name == "GenerateSingleFile":
            user_prompt = params.get("prompt", "").strip()
            if not user_prompt:
                return soap_fault(ver, True, "prompt is required")
            final_text, art_hash = "", ""
            for ev_type, ev_data in stream_llama_tokens(user_prompt):
                if ev_type == "error":
                    return soap_fault(ver, False, ev_data["message"])
                if ev_type == "done":
                    final_text = ev_data["text"]
                    art_hash = ev_data["hash"]
            save_as = params.get("saveAs", "").strip()
            if save_as:
                crud_write(save_as, final_text.encode("utf-8"), mode="write")
            inner = (
                f"<tns:GenerateSingleFileResponse>"
                f"<tns:hash>{xml_escape(art_hash)}</tns:hash>"
                f"<tns:html>{xml_escape(final_text)}</tns:html>"
                f"</tns:GenerateSingleFileResponse>"
            )
            return (200, resp_ct, soap_envelope(ver, inner))

        return soap_fault(ver, True, f"Unsupported SOAP operation: {op_name}")
    except (ValueError, PermissionError, FileNotFoundError, FileExistsError) as exc:
        return soap_fault(ver, True, str(exc))
    except Exception as exc:
        return soap_fault(ver, False, f"Internal SOAP execution error: {exc}")


class ThreadedHTTPServer(socketserver.ThreadingMixIn, http.server.HTTPServer):
    daemon_threads = True
    allow_reuse_address = True


class AIHostHandler(http.server.BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, fmt, *args):
        sys.stderr.write(f"[{now_iso()}] {self.client_address[0]} {fmt % args}\n")

    def _allowed_hosts(self) -> set:
        return {
            f"127.0.0.1:{HOST_PORT}",
            f"localhost:{HOST_PORT}",
            f"[::1]:{HOST_PORT}",
        }

    def _check_host_header(self) -> bool:
        host_hdr = (self.headers.get("Host") or "").strip().lower()
        return host_hdr in self._allowed_hosts()

    def _cors_origin(self) -> str:
        origin = (self.headers.get("Origin") or "").strip()
        if not origin:
            return ""
        same = {f"http://127.0.0.1:{HOST_PORT}", f"http://localhost:{HOST_PORT}"}
        if origin in same or origin in ALLOWED_ORIGINS:
            return origin
        return ""

    def _add_security_headers(self):
        self.send_header("X-Content-Type-Options", "nosniff")
        self.send_header("Cache-Control", "no-store")
        origin = self._cors_origin()
        if origin:
            self.send_header("Access-Control-Allow-Origin", origin)
            self.send_header("Vary", "Origin")
            self.send_header("Access-Control-Allow-Methods", "GET, POST, PUT, PATCH, DELETE, OPTIONS")
            self.send_header("Access-Control-Allow-Headers", "Content-Type, Authorization, X-AI-Token, SOAPAction")
            if self.headers.get("Access-Control-Request-Private-Network", "").lower() == "true":
                self.send_header("Access-Control-Allow-Private-Network", "true")

    def _check_auth(self) -> bool:
        tok = self.headers.get("X-AI-Token", "").strip()
        if not tok:
            auth = self.headers.get("Authorization", "")
            if auth.lower().startswith("bearer "):
                tok = auth[7:].strip()
        return bool(tok) and hmac.compare_digest(tok, HOST_TOKEN)

    def _send_bytes(self, status: int, content_type: str, data: bytes):
        self.send_response(status)
        self._add_security_headers()
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def _send_json(self, status: int, obj: dict):
        self._send_bytes(status, "application/json; charset=utf-8", json.dumps(obj).encode("utf-8"))

    def _read_body(self, max_bytes: int = MAX_JSON_BYTES) -> bytes:
        length = int(self.headers.get("Content-Length") or "0")
        if length < 0 or length > max_bytes:
            raise ValueError("Payload length out of bounds")
        return self.rfile.read(length) if length > 0 else b""

    def _guard_request(self, require_auth: bool = True) -> bool:
        if not self._check_host_header():
            self._send_json(421, {"error": "Invalid Host header (DNS rebinding guard)"})
            return False
        origin = self.headers.get("Origin", "").strip()
        if origin and not self._cors_origin():
            self._send_json(403, {"error": f"Origin rejected: {origin}"})
            return False
        if require_auth and not self._check_auth():
            self._send_json(401, {"error": "Missing or invalid X-AI-Token / Bearer token"})
            return False
        return True

    def do_OPTIONS(self):
        if not self._check_host_header():
            self._send_bytes(421, "text/plain", b"Invalid Host")
            return
        self.send_response(204)
        self._add_security_headers()
        self.send_header("Content-Length", "0")
        self.end_headers()

    def do_GET(self):
        parsed = urllib.parse.urlparse(self.path)
        path = parsed.path

        if path == "/health":
            if not self._guard_request(require_auth=False):
                return
            model = resolve_gguf_model()
            self._send_json(200, {
                "status": "ok",
                "model": os.path.basename(model) if model else "NONE",
                "llama_server_online": llama_server_healthy(),
                "completion_available": bool(LLAMA_COMPLETION and os.path.isfile(LLAMA_COMPLETION)),
                "cli_available": os.path.isfile(LLAMA_CLI) and os.access(LLAMA_CLI, os.X_OK),
            })
            return

        if path in ("/", "/builder.html"):
            if not self._guard_request(require_auth=False):
                return
            if not os.path.isfile(BUILDER_HTML_PATH):
                self._send_json(404, {"error": f"builder.html not found at {BUILDER_HTML_PATH}"})
                return
            with open(BUILDER_HTML_PATH, "rb") as f:
                self._send_bytes(200, "text/html; charset=utf-8", f.read())
            return

        if path == "/soap" and "wsdl" in parsed.query.lower():
            if not self._guard_request(require_auth=False):
                return
            self._send_bytes(200, "text/xml; charset=utf-8", build_wsdl().encode("utf-8"))
            return

        if not self._guard_request(require_auth=True):
            return

        try:
            if path == "/api/files":
                self._send_json(200, {"root": FILE_ROOT, "files": crud_list()})
                return
            if path.startswith("/api/files/"):
                rel = path[len("/api/files/"):]
                raw = crud_read(rel)
                ct, _ = mimetypes.guess_type(rel)
                self._send_bytes(200, ct or "application/octet-stream", raw)
                return
            if path == "/api/db/summary":
                with open(FILE_INDEX, "r", encoding="utf-8") as f:
                    idx = json.load(f)
                objs = [fn for fn in os.listdir(OBJECT_DIR) if fn.endswith(".json")]
                self._send_json(200, {
                    "object_count": len(objs),
                    "file_actions": len(idx.get("entries", [])),
                    "recent_entries": idx.get("entries", [])[-25:],
                })
                return
            if path.startswith("/api/objects/"):
                h = path[len("/api/objects/"):]
                if not re.fullmatch(r"[0-9a-f]{64}", h):
                    self._send_json(400, {"error": "Invalid SHA-256 hash"})
                    return
                meta_p = os.path.join(OBJECT_DIR, f"{h}.json")
                txt_p = os.path.join(OBJECT_DIR, f"{h}.txt")
                if not os.path.exists(meta_p):
                    self._send_json(404, {"error": "Object not found"})
                    return
                with open(meta_p, "r", encoding="utf-8") as f:
                    meta = json.load(f)
                content = ""
                if os.path.exists(txt_p):
                    with open(txt_p, "r", encoding="utf-8", errors="replace") as f:
                        content = f.read()
                self._send_json(200, {"meta": meta, "content": content})
                return
            self._send_json(404, {"error": "Not found"})
        except FileNotFoundError:
            self._send_json(404, {"error": "File not found"})
        except PermissionError as exc:
            self._send_json(403, {"error": str(exc)})
        except ValueError as exc:
            self._send_json(400, {"error": str(exc)})
        except Exception as exc:
            self._send_json(500, {"error": str(exc)})

    def do_POST(self):
        parsed = urllib.parse.urlparse(self.path)
        path = parsed.path
        if not self._guard_request(require_auth=True):
            return

        try:
            if path == "/soap":
                raw = self._read_body(MAX_SOAP_BYTES)
                status, ct, resp_bytes = parse_soap_request(
                    raw,
                    self.headers.get("Content-Type", ""),
                    self.headers.get("SOAPAction", ""),
                )
                self._send_bytes(status, ct, resp_bytes)
                return

            raw = self._read_body()
            if path.startswith("/api/files/"):
                rel = path[len("/api/files/"):]
                res = crud_write(rel, raw, mode="create")
                self._send_json(201, res)
                return

            payload = json.loads(raw.decode("utf-8")) if raw else {}

            if path == "/api/hash":
                txt = str(payload.get("text", ""))
                self._send_json(200, {"sha256": sha256_bytes(txt.encode("utf-8"))})
                return

            if path == "/api/url/fetch":
                target_url = str(payload.get("url", ""))
                self._send_json(200, fetch_safe_url(target_url))
                return

            if path == "/api/ai/run":
                prompt = str(payload.get("prompt", "")).strip()
                if not prompt:
                    self._send_json(400, {"error": "prompt required"})
                    return
                out = {}
                for ev_type, ev_data in stream_llama_tokens(
                    prompt=prompt,
                    system_prompt=str(payload.get("system", "")),
                    ctx=int(payload.get("ctx", DEFAULT_CTX)),
                    predict=int(payload.get("predict", DEFAULT_PREDICT)),
                    temp=float(payload.get("temperature", DEFAULT_TEMP)),
                    mode=str(payload.get("mode", "direct")),
                    views=int(payload.get("views", 1)),
                ):
                    if ev_type == "error":
                        self._send_json(500, ev_data)
                        return
                    if ev_type == "done":
                        out = ev_data
                self._send_json(200, out)
                return

            if path == "/api/ai/stream":
                prompt = str(payload.get("prompt", "")).strip()
                if not prompt:
                    self._send_json(400, {"error": "prompt required"})
                    return
                self.send_response(200)
                self._add_security_headers()
                self.send_header("Content-Type", "text/event-stream; charset=utf-8")
                self.send_header("X-Accel-Buffering", "no")
                self.end_headers()
                cancel = threading.Event()
                try:
                    for ev_type, ev_data in stream_llama_tokens(
                        prompt=prompt,
                        system_prompt=str(payload.get("system", "")),
                        ctx=int(payload.get("ctx", DEFAULT_CTX)),
                        predict=int(payload.get("predict", DEFAULT_PREDICT)),
                        temp=float(payload.get("temperature", DEFAULT_TEMP)),
                        mode=str(payload.get("mode", "direct")),
                        views=int(payload.get("views", 1)),
                        cancel_event=cancel,
                    ):
                        msg = f"event: {ev_type}\ndata: {json.dumps(ev_data)}\n\n".encode("utf-8")
                        self.wfile.write(msg)
                        self.wfile.flush()
                except (BrokenPipeError, ConnectionResetError):
                    cancel.set()
                return

            self._send_json(404, {"error": "Not found"})
        except FileExistsError:
            self._send_json(409, {"error": "File already exists; use PUT to overwrite"})
        except PermissionError as exc:
            self._send_json(403, {"error": str(exc)})
        except ValueError as exc:
            self._send_json(400, {"error": str(exc)})
        except Exception as exc:
            self._send_json(500, {"error": str(exc)})

    def do_PUT(self):
        parsed = urllib.parse.urlparse(self.path)
        if not self._guard_request(require_auth=True):
            return
        if not parsed.path.startswith("/api/files/"):
            self._send_json(404, {"error": "Not found"})
            return
        try:
            raw = self._read_body()
            rel = parsed.path[len("/api/files/"):]
            self._send_json(200, crud_write(rel, raw, mode="write"))
        except PermissionError as exc:
            self._send_json(403, {"error": str(exc)})
        except ValueError as exc:
            self._send_json(400, {"error": str(exc)})

    def do_PATCH(self):
        parsed = urllib.parse.urlparse(self.path)
        if not self._guard_request(require_auth=True):
            return
        if not parsed.path.startswith("/api/files/"):
            self._send_json(404, {"error": "Not found"})
            return
        try:
            raw = self._read_body()
            rel = parsed.path[len("/api/files/"):]
            self._send_json(200, crud_write(rel, raw, mode="append"))
        except PermissionError as exc:
            self._send_json(403, {"error": str(exc)})
        except ValueError as exc:
            self._send_json(400, {"error": str(exc)})

    def do_DELETE(self):
        parsed = urllib.parse.urlparse(self.path)
        if not self._guard_request(require_auth=True):
            return
        if not parsed.path.startswith("/api/files/"):
            self._send_json(404, {"error": "Not found"})
            return
        try:
            rel = parsed.path[len("/api/files/"):]
            self._send_json(200, crud_delete(rel))
        except FileNotFoundError:
            self._send_json(404, {"error": "File not found"})
        except PermissionError as exc:
            self._send_json(403, {"error": str(exc)})
        except ValueError as exc:
            self._send_json(400, {"error": str(exc)})


def main():
    global HOST_BIND, HOST_PORT, HOST_TOKEN
    parser = argparse.ArgumentParser(description="Local AI Host Bridge for ai.sh + WebKit Builder")
    parser.add_argument("--host", default=HOST_BIND)
    parser.add_argument("--port", type=int, default=HOST_PORT)
    args = parser.parse_args()
    HOST_BIND, HOST_PORT = args.host, args.port
    ensure_dirs()
    HOST_TOKEN = load_or_create_token()

    sys.stdout.write(
        f"[ai_host] URL   : http://{HOST_BIND}:{HOST_PORT}/\n"
        f"[ai_host] WSDL  : http://{HOST_BIND}:{HOST_PORT}/soap?wsdl\n"
        f"[ai_host] ROOT  : {FILE_ROOT}\n"
        f"[ai_host] MODEL : {resolve_gguf_model() or 'NONE'}\n"
        f"[ai_host] TOKEN : {HOST_TOKEN}\n"
    )
    sys.stdout.flush()
    server = ThreadedHTTPServer((HOST_BIND, HOST_PORT), AIHostHandler)
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        server.shutdown()


if __name__ == "__main__":
    main()

```
## Component 3: WebKit-Hardened HTML5 Single-File Builder (builder.html)
Save this complete application as builder.html beside ai_host.py. All styles, vanilla classic <script> code (avoiding ES modules so exported files also work offline over file://), OPFS/IndexedDB storage, SOAP 1.1/1.2 workbench, URL proxy loader, gzip URL-hash sharer, and autonomous HTML5 repair engine are self-contained. On mobile Safari/WebKit and Android WebView, it applies 100dvh / -webkit-fill-available, viewport-fit=cover, env(safe-area-inset-*, 0px), and a 16px input floor, while complementing standard Blob exports with an optional native BlobDownloader JS bridge, a data: URI fallback, and direct Host CRUD persistence for Android WebView environments affected by blob: download bugs.
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Autonomous Local AI HTML5 Single-File Builder</title>
<style>
  :root {
    --bg: #0d1117;
    --panel: #161b22;
    --border: #30363d;
    --text: #e6edf3;
    --muted: #8b949e;
    --accent: #2f81f7;
    --ok: #3fb950;
    --warn: #d29922;
    --err: #f85149;
    --mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    --sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0;
    padding: 0;
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    height: 100vh;
    height: -webkit-fill-available;
    height: 100dvh;
    overflow: hidden;
    overscroll-behavior: contain;
  }
  .shell {
    display: flex;
    flex-direction: column;
    height: 100%;
    padding: env(safe-area-inset-top, 0px) env(safe-area-inset-right, 0px) env(safe-area-inset-bottom, 0px) env(safe-area-inset-left, 0px);
  }
  header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
  }
  header h1 {
    font-size: 15px;
    margin: 0 auto 0 0;
    letter-spacing: 0.2px;
  }
  .pill {
    font-size: 12px;
    padding: 3px 8px;
    border-radius: 999px;
    border: 1px solid var(--border);
    background: var(--bg);
    color: var(--muted);
  }
  .pill.ok { color: var(--ok); border-color: var(--ok); }
  .pill.err { color: var(--err); border-color: var(--err); }
  input, textarea, select, button {
    font-family: inherit;
    font-size: max(16px, 0.95rem);
    color: var(--text);
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 6px 10px;
  }
  button {
    cursor: pointer;
    background: #21262d;
  }
  button.primary {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
    font-weight: 600;
  }
  button:disabled { opacity: 0.5; cursor: not-allowed; }
  .tabs {
    display: flex;
    gap: 4px;
    padding: 6px 12px 0;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
    overflow-x: auto;
  }
  .tab {
    border-bottom-left-radius: 0;
    border-bottom-right-radius: 0;
    border-bottom: none;
    padding: 6px 12px;
    font-size: 14px;
    color: var(--muted);
  }
  .tab.active {
    background: var(--bg);
    color: var(--text);
    border-color: var(--border);
  }
  main {
    flex: 1;
    display: grid;
    grid-template-columns: minmax(300px, 44%) 1fr;
    min-height: 0;
  }
  @media (max-width: 900px) {
    main { grid-template-columns: 1fr; grid-template-rows: 52% 48%; }
  }
  .pane {
    display: flex;
    flex-direction: column;
    min-height: 0;
    border-right: 1px solid var(--border);
    overflow: hidden;
  }
  .pane-body {
    flex: 1;
    overflow-y: auto;
    padding: 12px;
    display: flex;
    flex-direction: column;
    gap: 10px;
    -webkit-overflow-scrolling: touch;
  }
  .row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
  .col { display: flex; flex-direction: column; gap: 4px; }
  .grow { flex: 1; min-width: 140px; }
  label { font-size: 12px; color: var(--muted); }
  textarea {
    font-family: var(--mono);
    font-size: max(16px, 0.85rem);
    resize: vertical;
    min-height: 96px;
  }
  pre.log {
    margin: 0;
    padding: 10px;
    background: #090c10;
    border: 1px solid var(--border);
    border-radius: 6px;
    font-family: var(--mono);
    font-size: 12px;
    white-space: pre-wrap;
    word-break: break-word;
    max-height: 220px;
    overflow-y: auto;
  }
  .preview-wrap {
    display: flex;
    flex-direction: column;
    min-height: 0;
    height: 100%;
  }
  .preview-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    padding: 8px 12px;
    background: var(--panel);
    border-bottom: 1px solid var(--border);
    align-items: center;
  }
  iframe#previewFrame {
    flex: 1;
    width: 100%;
    border: none;
    background: #fff;
  }
  .hidden { display: none !important; }
  .file-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 6px 8px;
    border: 1px solid var(--border);
    border-radius: 6px;
    font-size: 13px;
  }
</style>
</head>
<body>
<div class="shell">
  <header>
    <h1>Local AI Single-File HTML5 Builder</h1>
    <span id="healthPill" class="pill">Checking Host...</span>
    <span id="storagePill" class="pill">Storage: Probing...</span>
    <span id="secPill" class="pill">Context: ...</span>
    <input id="hostUrl" class="grow" type="url" value="http://127.0.0.1:8080" aria-label="Host URL">
    <input id="hostToken" class="grow" type="password" placeholder="Paste X-AI-Token" aria-label="Host Token">
    <button id="connectBtn" class="primary">Connect</button>
  </header>

  <nav class="tabs" role="tablist">
    <button class="tab active" data-tab="builder">Autonomous Builder</button>
    <button class="tab" data-tab="crud">CRUD &amp; OPFS</button>
    <button class="tab" data-tab="soap">SOAP 1.1 / 1.2</button>
    <button class="tab" data-tab="url">URL Context</button>
    <button class="tab" data-tab="source">Raw HTML5 Source</button>
  </nav>

  <main>
    <section class="pane">
      <div id="tab-builder" class="pane-body">
        <div class="row">
          <div class="col grow">
            <label for="buildMode">Execution Engine</label>
            <select id="buildMode">
              <option value="direct">Direct Streaming (llama-server / completion / PTY)</option>
              <option value="orchestrated">ai.sh 2PI/POV Orchestrator</option>
            </select>
          </div>
          <div class="col">
            <label for="povViews">POV Views (Orchestrated)</label>
            <select id="povViews">
              <option value="1" selected>1 (Single-Pass)</option>
              <option value="4">4 (Compact Synthesis)</option>
              <option value="8">8 (16K+ Ctx Only)</option>
            </select>
          </div>
          <div class="col">
            <label for="ctxSize">Context</label>
            <input id="ctxSize" type="number" value="8192" min="2048" max="32768" step="1024" style="width:110px">
          </div>
          <div class="col">
            <label for="maxPredict">Max Tokens</label>
            <input id="maxPredict" type="number" value="3072" min="256" max="8192" step="256" style="width:110px">
          </div>
          <div class="col">
            <label for="repairMax">Auto-Repairs</label>
            <input id="repairMax" type="number" value="2" min="0" max="5" style="width:85px">
          </div>
        </div>

        <div class="col">
          <label for="promptInput">Application Specification (Autonomous Builder Loop)</label>
          <textarea id="promptInput" rows="6" placeholder="Describe the single-file HTML5 app to build autonomously (e.g., offline expense ledger with IndexedDB persistence, SVG charts, and CSV export)..."></textarea>
        </div>

        <div class="row">
          <button id="buildBtn" class="primary">Build &amp; Verify Autonomously</button>
          <button id="abortBtn" disabled>Abort</button>
          <label style="display:flex;align-items:center;gap:4px;">
            <input id="includeUrlCtx" type="checkbox"> Inject fetched URL context
          </label>
        </div>

        <div class="col">
          <label>Autonomous Loop Telemetry &amp; Validation Log</label>
          <pre id="telemetryLog" class="log">Ready.</pre>
        </div>
      </div>

      <div id="tab-crud" class="pane-body hidden">
        <div class="row">
          <input id="crudFilename" class="grow" type="text" value="builds/app.html" placeholder="Relative path inside FILE_ROOT & OPFS">
          <button id="crudLoadBtn">Read</button>
          <button id="crudCreateBtn">Create</button>
          <button id="crudSaveBtn" class="primary">Write</button>
          <button id="crudDeleteBtn">Delete</button>
        </div>
        <div class="row">
          <button id="refreshCrudBtn">Refresh Lists</button>
          <button id="dbSummaryBtn">Host DB Summary</button>
        </div>
        <label>Host Sandboxed Files ($FILE_ROOT)</label>
        <div id="hostFileList" class="col"></div>
        <label>Browser Local Workspace (OPFS / IndexedDB Fallback)</label>
        <div id="localFileList" class="col"></div>
      </div>

      <div id="tab-soap" class="pane-body hidden">
        <div class="row">
          <select id="soapVersion">
            <option value="1.2">SOAP 1.2 (application/soap+xml)</option>
            <option value="1.1">SOAP 1.1 (text/xml + SOAPAction)</option>
          </select>
          <select id="soapTemplate">
            <option value="GetStatus">GetStatus</option>
            <option value="CrudFile">CrudFile (List)</option>
            <option value="FetchUrl">FetchUrl</option>
            <option value="GenerateSingleFile">GenerateSingleFile</option>
          </select>
          <button id="soapSendBtn" class="primary">Send SOAP Envelope</button>
          <button id="soapWsdlBtn">Fetch WSDL</button>
        </div>
        <label for="soapReqXml">SOAP XML Request Envelope</label>
        <textarea id="soapReqXml" rows="8"></textarea>
        <label for="soapRespXml">SOAP XML Response / Fault</label>
        <textarea id="soapRespXml" rows="8" readonly></textarea>
      </div>

      <div id="tab-url" class="pane-body hidden">
        <div class="row">
          <input id="fetchUrlInput" class="grow" type="url" placeholder="https://example.org/spec.html">
          <button id="fetchUrlBtn" class="primary">Safe Fetch via Host</button>
        </div>
        <div id="urlMeta" class="pill">No URL fetched yet.</div>
        <label for="urlBody">Fetched Content (SSRF-Filtered)</label>
        <textarea id="urlBody" rows="10" readonly></textarea>
      </div>

      <div id="tab-source" class="pane-body hidden">
        <div class="row">
          <button id="applySourceBtn" class="primary">Run Probe &amp; Render Source</button>
          <button id="copySourceBtn">Copy HTML5</button>
        </div>
        <textarea id="rawSource" style="flex:1;min-height:360px;" spellcheck="false"></textarea>
      </div>
    </section>

    <section class="preview-wrap">
      <div class="preview-bar">
        <strong style="font-size:13px;">Sandboxed Preview</strong>
        <span id="artifactHash" class="pill">SHA-256: none</span>
        <button id="exportBlobBtn">Export File</button>
        <button id="exportDataBtn">Data-URI Fallback</button>
        <button id="shareUrlBtn">Share #URL</button>
      </div>
      <iframe id="previewFrame"
              title="Generated HTML5 Single-File Sandbox"
              sandbox="allow-scripts allow-modals allow-downloads"></iframe>
    </section>
  </main>
</div>

<script>
(function () {
  "use strict";

  var $ = function (id) { return document.getElementById(id); };
  var currentAbort = null;
  var activeHtml = "<!DOCTYPE html><html><body style='font-family:sans-serif;padding:24px'><h2>Autonomous Builder Ready</h2><p>Enter a prompt on the left to stream, validate, repair, and save a single-file HTML5 app.</p></body></html>";

  var hostUrlEl = $("hostUrl");
  var hostTokEl = $("hostToken");
  if (window.location.protocol.indexOf("http") === 0) {
    hostUrlEl.value = window.location.origin;
  }
  hostTokEl.value = localStorage.getItem("ai_builder_token") || "";
  $("secPill").textContent = window.isSecureContext ? "SecureContext: Yes" : "SecureContext: No";
  $("secPill").className = "pill " + (window.isSecureContext ? "ok" : "err");

  function getBaseUrl() { return hostUrlEl.value.replace(/\/+$/, ""); }
  function authHeaders(extra) {
    return Object.assign({ "X-AI-Token": hostTokEl.value.trim() }, extra || {});
  }
  function logLine(msg) {
    var el = $("telemetryLog");
    el.textContent += "\n[" + new Date().toISOString().slice(11, 19) + "] " + msg;
    el.scrollTop = el.scrollHeight;
  }

  async function computeSha256(text) {
    if (window.crypto && window.crypto.subtle && window.isSecureContext) {
      var bytes = new TextEncoder().encode(text);
      var digest = await window.crypto.subtle.digest("SHA-256", bytes);
      return Array.from(new Uint8Array(digest)).map(function (b) {
        return b.toString(16).padStart(2, "0");
      }).join("");
    }
    try {
      var r = await fetch(getBaseUrl() + "/api/hash", {
        method: "POST",
        headers: authHeaders({ "Content-Type": "application/json" }),
        body: JSON.stringify({ text: text })
      });
      if (r.ok) {
        var j = await r.json();
        return j.sha256;
      }
    } catch (e) {}
    return "unverified-nonsecure";
  }

  var LocalStore = {
    mode: "detecting",
    opfsRoot: null,
    idb: null,
    init: async function () {
      if (navigator.storage && navigator.storage.getDirectory && window.isSecureContext) {
        try {
          this.opfsRoot = await navigator.storage.getDirectory();
          this.mode = "OPFS";
          return "OPFS";
        } catch (e) {}
      }
      try {
        this.idb = await new Promise(function (resolve, reject) {
          var req = indexedDB.open("ai_singlefile_builder_db", 1);
          req.onupgradeneeded = function () {
            req.result.createObjectStore("files", { keyPath: "path" });
          };
          req.onsuccess = function () { resolve(req.result); };
          req.onerror = function () { reject(req.error); };
        });
        this.mode = "IndexedDB";
        return "IndexedDB";
      } catch (e) {
        this.mode = "Memory";
        return "Memory";
      }
    },
    write: async function (path, content) {
      var clean = path.replace(/^\/+/, "").replace(/[^a-zA-Z0-9._\-\/]/g, "_");
      if (this.mode === "OPFS" && this.opfsRoot) {
        var parts = clean.split("/");
        var fname = parts.pop();
        var dir = this.opfsRoot;
        for (var i = 0; i < parts.length; i++) {
          dir = await dir.getDirectoryHandle(parts[i], { create: true });
        }
        var fh = await dir.getFileHandle(fname, { create: true });
        var w = await fh.createWritable();
        await w.write(content);
        await w.close();
        return;
      }
      if (this.mode === "IndexedDB" && this.idb) {
        var db = this.idb;
        await new Promise(function (resolve, reject) {
          var tx = db.transaction("files", "readwrite");
          tx.objectStore("files").put({ path: clean, content: content, updated: new Date().toISOString() });
          tx.oncomplete = resolve;
          tx.onerror = function () { reject(tx.error); };
        });
      }
    },
    read: async function (path) {
      var clean = path.replace(/^\/+/, "");
      if (this.mode === "OPFS" && this.opfsRoot) {
        var parts = clean.split("/");
        var fname = parts.pop();
        var dir = this.opfsRoot;
        for (var i = 0; i < parts.length; i++) {
          dir = await dir.getDirectoryHandle(parts[i]);
        }
        var fh = await dir.getFileHandle(fname);
        var file = await fh.getFile();
        return await file.text();
      }
      if (this.mode === "IndexedDB" && this.idb) {
        var db = this.idb;
        return await new Promise(function (resolve, reject) {
          var tx = db.transaction("files", "readonly");
          var req = tx.objectStore("files").get(clean);
          req.onsuccess = function () { resolve(req.result ? req.result.content : ""); };
          req.onerror = function () { reject(req.error); };
        });
      }
      return "";
    },
    list: async function () {
      if (this.mode === "OPFS" && this.opfsRoot) {
        var out = [];
        async function walk(dir, prefix) {
          for await (var entry of dir.values()) {
            var p = prefix ? prefix + "/" + entry.name : entry.name;
            if (entry.kind === "file") out.push(p);
            else if (entry.kind === "directory") await walk(entry, p);
          }
        }
        await walk(this.opfsRoot, "");
        return out.sort();
      }
      if (this.mode === "IndexedDB" && this.idb) {
        var db = this.idb;
        return await new Promise(function (resolve) {
          var tx = db.transaction("files", "readonly");
          var req = tx.objectStore("files").getAllKeys();
          req.onsuccess = function () { resolve(req.result || []); };
          req.onerror = function () { resolve([]); };
        });
      }
      return [];
    },
    del: async function (path) {
      var clean = path.replace(/^\/+/, "");
      if (this.mode === "OPFS" && this.opfsRoot) {
        var parts = clean.split("/");
        var fname = parts.pop();
        var dir = this.opfsRoot;
        for (var i = 0; i < parts.length; i++) {
          dir = await dir.getDirectoryHandle(parts[i]);
        }
        await dir.removeEntry(fname);
        return;
      }
      if (this.mode === "IndexedDB" && this.idb) {
        var db = this.idb;
        await new Promise(function (resolve) {
          var tx = db.transaction("files", "readwrite");
          tx.objectStore("files").delete(clean);
          tx.oncomplete = resolve;
        });
      }
    }
  };

  function extractHtml5(raw) {
    var m = raw.match(/```html\s*([\s\S]*?)```/i) || raw.match(/```\s*(<!DOCTYPE[\s\S]*?)```/i);
    if (m) return m[1].trim();
    var idx = raw.search(/<!DOCTYPE\s+html/i);
    if (idx >= 0) {
      var endIdx = raw.toLowerCase().lastIndexOf("</html>");
      return endIdx > idx ? raw.slice(idx, endIdx + 7).trim() : raw.slice(idx).trim();
    }
    return raw.trim();
  }

  function staticValidateHtml5(html) {
    var errs = [];
    if (!/<!DOCTYPE\s+html\s*>/i.test(html)) errs.push("Missing <!DOCTYPE html> declaration.");
    if (!/<html[\s>]/i.test(html) || !/<\/html>/i.test(html)) errs.push("Truncated document: missing <html> or </html>.");
    if (!/<\/body>/i.test(html)) errs.push("Truncated document: missing </body>.");
    if (/<(script|link)[^>]+(src|href)=["']https?:\/\//i.test(html)) {
      errs.push("Contains external HTTP/HTTPS <script> or <link> dependency; must be 100% offline single-file.");
    }
    var doc = new DOMParser().parseFromString(html, "text/html");
    if (doc.querySelectorAll("parsererror").length > 0) {
      errs.push("HTML parser error detected.");
    }
    var scripts = doc.querySelectorAll("script");
    for (var i = 0; i < scripts.length; i++) {
      var st = (scripts[i].getAttribute("type") || "").toLowerCase();
      if (st && st !== "text/javascript" && st !== "application/javascript") continue;
      if (scripts[i].getAttribute("type") === "module") {
        errs.push("Avoid <script type='module'> in single-file artifacts so file:// remains functional.");
      }
      try {
        new Function(scripts[i].textContent || "");
      } catch (e) {
        errs.push("Inline JS syntax error in <script #" + (i + 1) + ">: " + e.message);
      }
    }
    return errs;
  }

  function runSandboxProbe(html) {
    return new Promise(function (resolve) {
      var frame = $("previewFrame");
      var runtimeErrors = [];
      var settled = false;
      var probeScript =
        "<script>(function(){var E=[];" +
        "window.addEventListener('error',function(e){E.push(e.message||'RuntimeError');});" +
        "window.addEventListener('unhandledrejection',function(e){E.push(String(e.reason||'UnhandledRejection'));});" +
        "setTimeout(function(){window.parent.postMessage({type:'wb_probe',errors:E},'*');},350);" +
        "})();<\/script>";
      var instrumented = /<head[^>]*>/i.test(html)
        ? html.replace(/<head([^>]*)>/i, "<head$1>" + probeScript)
        : probeScript + html;

      function onMsg(ev) {
        if (ev.source !== frame.contentWindow) return;
        if (!ev.data || ev.data.type !== "wb_probe") return;
        cleanup();
        resolve(ev.data.errors || []);
      }
      function cleanup() {
        if (settled) return;
        settled = true;
        window.removeEventListener("message", onMsg);
      }
      window.addEventListener("message", onMsg);
      frame.srcdoc = instrumented;
      setTimeout(function () {
        if (!settled) {
          cleanup();
          resolve(runtimeErrors);
        }
      }, 1500);
    });
  }

  async function commitArtifact(html, sourceTag, renderPreview) {
    activeHtml = html;
    $("rawSource").value = html;
    if (renderPreview) $("previewFrame").srcdoc = html;
    var h = await computeSha256(html);
    $("artifactHash").textContent = "SHA-256: " + h.slice(0, 16) + "...";
    var target = $("crudFilename").value.trim() || "builds/app.html";
    await LocalStore.write(target, html);
    logLine("Saved (" + LocalStore.mode + "): " + target + " [" + sourceTag + "]");
    if (hostTokEl.value.trim()) {
      try {
        var r = await fetch(getBaseUrl() + "/api/files/" + encodeURIComponent(target).replace(/%2F/g, "/"), {
          method: "PUT",
          headers: authHeaders({ "Content-Type": "text/html; charset=utf-8" }),
          body: html
        });
        if (r.ok) logLine("Synced to Host CRUD: " + target);
      } catch (e) {
        logLine("Host CRUD sync skipped: " + e.message);
      }
    }
    await refreshCrudLists();
  }

  async function streamGeneration(promptText, systemText) {
    currentAbort = new AbortController();
    var resp = await fetch(getBaseUrl() + "/api/ai/stream", {
      method: "POST",
      headers: authHeaders({ "Content-Type": "application/json" }),
      signal: currentAbort.signal,
      body: JSON.stringify({
        prompt: promptText,
        system: systemText,
        ctx: parseInt($("ctxSize").value, 10) || 8192,
        predict: parseInt($("maxPredict").value, 10) || 3072,
        mode: $("buildMode").value,
        views: parseInt($("povViews").value, 10) || 1
      })
    });
    if (!resp.ok) {
      throw new Error("HTTP " + resp.status + ": " + (await resp.text()));
    }
    var reader = resp.body.getReader();
    var decoder = new TextDecoder();
    var buf = "";
    var acc = "";
    var currentEvent = "message";

    function processBlock(block) {
      var lines = block.split("\n");
      for (var i = 0; i < lines.length; i++) {
        var line = lines[i];
        if (line.indexOf("event:") === 0) {
          currentEvent = line.slice(6).trim();
        } else if (line.indexOf("data:") === 0) {
          var dataObj = JSON.parse(line.slice(5).trim());
          if (currentEvent === "meta") {
            logLine("Stream backend=" + dataObj.backend + (dataObj.model ? " model=" + dataObj.model : ""));
          } else if (currentEvent === "status") {
            logLine(dataObj.message);
          } else if (currentEvent === "token") {
            acc += dataObj.text;
            $("rawSource").value = acc;
          } else if (currentEvent === "error") {
            throw new Error(dataObj.message);
          } else if (currentEvent === "done") {
            if (dataObj.text && !acc) acc = dataObj.text;
            logLine("Generation finished in " + dataObj.elapsed_ms + " ms (ledger " + (dataObj.hash || "").slice(0, 12) + ")");
          }
        }
      }
    }

    while (true) {
      var chunk = await reader.read();
      if (chunk.done) break;
      buf += decoder.decode(chunk.value, { stream: true });
      var parts = buf.split("\n\n");
      buf = parts.pop();
      for (var p = 0; p < parts.length; p++) {
        if (parts[p].trim()) processBlock(parts[p]);
      }
    }
    if (buf.trim()) processBlock(buf);
    return acc;
  }

  async function runAutonomousBuild() {
    var spec = $("promptInput").value.trim();
    if (!spec) { alert("Enter a build specification first."); return; }
    if (!hostTokEl.value.trim()) { alert("Paste X-AI-Token from ai_host.py startup output."); return; }

    $("buildBtn").disabled = true;
    $("abortBtn").disabled = false;
    $("telemetryLog").textContent = "";
    logLine("Starting autonomous single-file HTML5 build...");

    var sysPrompt =
      "Output ONLY one complete, valid, offline HTML5 single-file document starting with <!DOCTYPE html> and ending with </html>. " +
      "Inline all CSS and vanilla JS (<script>, NOT type=module). Use zero external URLs/CDNs. " +
      "Ensure mobile WebKit compatibility: viewport-fit=cover, 100dvh, font-size >= 16px on inputs.";

    var fullPrompt = spec;
    if ($("includeUrlCtx").checked && $("urlBody").value.trim()) {
      fullPrompt += "\n\nREFERENCE URL CONTENT:\n" + $("urlBody").value.slice(0, 4000);
    }

    var maxRepairs = parseInt($("repairMax").value, 10) || 0;
    try {
      var raw = await streamGeneration(fullPrompt, sysPrompt);
      var html = extractHtml5(raw);

      for (var attempt = 0; attempt <= maxRepairs; attempt++) {
        var staticErrs = staticValidateHtml5(html);
        var runtimeErrs = staticErrs.length === 0 ? await runSandboxProbe(html) : [];
        var allErrs = staticErrs.concat(runtimeErrs);

        if (allErrs.length === 0) {
          logLine("Validation PASSED (attempt " + (attempt + 1) + ").");
          await commitArtifact(html, "verified", false);
          break;
        }
        logLine("Validation found " + allErrs.length + " issue(s): " + allErrs.join(" | "));
        if (attempt === maxRepairs) {
          logLine("Max repair iterations reached; committing latest candidate.");
          await commitArtifact(html, "unverified", true);
          break;
        }
        logLine("Triggering autonomous repair iteration " + (attempt + 1) + "/" + maxRepairs + "...");
        var repairPrompt =
          "Repair this HTML5 single-file document so it passes all checks and ends cleanly with </html>.\n\n" +
          "ERRORS:\n- " + allErrs.join("\n- ") + "\n\nORIGINAL TASK:\n" + spec + "\n\nBROKEN HTML:\n" + html.slice(0, 10000);
        raw = await streamGeneration(repairPrompt, sysPrompt);
        html = extractHtml5(raw);
      }
    } catch (err) {
      logLine("ERROR: " + err.message);
    } finally {
      $("buildBtn").disabled = false;
      $("abortBtn").disabled = true;
      currentAbort = null;
    }
  }

  async function checkHostHealth() {
    var pill = $("healthPill");
    try {
      var r = await fetch(getBaseUrl() + "/health");
      if (!r.ok) throw new Error("HTTP " + r.status);
      var d = await r.json();
      pill.textContent = "Host OK (" + d.model + ")";
      pill.className = "pill ok";
    } catch (e) {
      pill.textContent = "Host Offline";
      pill.className = "pill err";
    }
  }

  async function refreshCrudLists() {
    var localList = $("localFileList");
    localList.innerHTML = "";
    var lFiles = await LocalStore.list();
    lFiles.forEach(function (p) {
      var div = document.createElement("div");
      div.className = "file-item";
      div.textContent = p;
      var btn = document.createElement("button");
      btn.textContent = "Load";
      btn.onclick = async function () {
        $("crudFilename").value = p;
        var txt = await LocalStore.read(p);
        await applyRawAndPreview(txt);
      };
      div.appendChild(btn);
      localList.appendChild(div);
    });

    var hostList = $("hostFileList");
    hostList.innerHTML = "";
    if (!hostTokEl.value.trim()) return;
    try {
      var r = await fetch(getBaseUrl() + "/api/files", { headers: authHeaders() });
      if (!r.ok) return;
      var d = await r.json();
      (d.files || []).forEach(function (item) {
        var div = document.createElement("div");
        div.className = "file-item";
        div.textContent = item.path + " (" + item.size + " B)";
        var btn = document.createElement("button");
        btn.textContent = "Open";
        btn.onclick = async function () {
          $("crudFilename").value = item.path;
          var fr = await fetch(getBaseUrl() + "/api/files/" + encodeURIComponent(item.path).replace(/%2F/g, "/"), { headers: authHeaders() });
          if (fr.ok) await applyRawAndPreview(await fr.text());
        };
        div.appendChild(btn);
        hostList.appendChild(div);
      });
    } catch (e) {}
  }

  async function applyRawAndPreview(html) {
    activeHtml = html;
    $("rawSource").value = html;
    var h = await computeSha256(html);
    $("artifactHash").textContent = "SHA-256: " + h.slice(0, 16) + "...";
    var errs = await runSandboxProbe(html);
    logLine("Preview loaded. Runtime errors: " + (errs.length ? errs.join("; ") : "none"));
  }

  function updateSoapTemplate() {
    var ver = $("soapVersion").value;
    var op = $("soapTemplate").value;
    var ns = ver === "1.2" ? "http://www.w3.org/2003/05/soap-envelope" : "http://schemas.xmlsoap.org/soap/envelope/";
    var bodyMap = {
      GetStatus: "<tns:GetStatus/>",
      CrudFile: "<tns:CrudFile><tns:action>list</tns:action><tns:path>.</tns:path></tns:CrudFile>",
      FetchUrl: "<tns:FetchUrl><tns:url>https://example.org/</tns:url></tns:FetchUrl>",
      GenerateSingleFile: "<tns:GenerateSingleFile><tns:prompt>Minimal single-file HTML5 clock</tns:prompt><tns:saveAs>builds/soap_clock.html</tns:saveAs></tns:GenerateSingleFile>"
    };
    $("soapReqXml").value =
      '<?xml version="1.0" encoding="UTF-8"?>\n' +
      '<soap:Envelope xmlns:soap="' + ns + '" xmlns:tns="urn:local:ai:builder:v1">\n' +
      '  <soap:Body>\n    ' + bodyMap[op] + '\n  </soap:Body>\n</soap:Envelope>';
  }

  function bytesToB64Url(bytes) {
    var bin = "";
    for (var i = 0; i < bytes.length; i++) bin += String.fromCharCode(bytes[i]);
    return btoa(bin).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
  }

  function b64UrlToBytes(b64u) {
    var b64 = b64u.replace(/-/g, "+").replace(/_/g, "/");
    var rawBin = atob(b64);
    return Uint8Array.from(rawBin, function (c) { return c.charCodeAt(0); });
  }

  $("exportBlobBtn").onclick = function () {
    var name = ($("crudFilename").value.split("/").pop() || "artifact.html");
    var blob = new Blob([activeHtml], { type: "text/html;charset=utf-8" });
    if (window.BlobDownloader && typeof window.BlobDownloader.saveBase64 === "function") {
      var fr = new FileReader();
      fr.onload = function () { window.BlobDownloader.saveBase64(fr.result, name, "text/html"); };
      fr.readAsDataURL(blob);
      return;
    }
    var url = URL.createObjectURL(blob);
    var a = document.createElement("a");
    a.href = url;
    a.download = name;
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
  };

  $("exportDataBtn").onclick = function () {
    var name = ($("crudFilename").value.split("/").pop() || "artifact.html");
    var dataUri = "data:text/html;charset=utf-8," + encodeURIComponent(activeHtml);
    var a = document.createElement("a");
    a.href = dataUri;
    a.download = name;
    document.body.appendChild(a);
    a.click();
    a.remove();
  };

  $("shareUrlBtn").onclick = async function () {
    var rawBytes = new TextEncoder().encode(activeHtml);
    var encoded = "";
    if (typeof CompressionStream !== "undefined") {
      var cs = new CompressionStream("gzip");
      var w = cs.writable.getWriter();
      w.write(rawBytes);
      w.close();
      var buf = await new Response(cs.readable).arrayBuffer();
      encoded = "gz." + bytesToB64Url(new Uint8Array(buf));
    } else {
      encoded = "b64." + bytesToB64Url(rawBytes);
    }
    window.location.hash = "artifact=" + encoded;
    if (navigator.clipboard && navigator.clipboard.writeText) {
      await navigator.clipboard.writeText(window.location.href);
      logLine("Copied shareable #artifact URL (" + encoded.length + " chars) to clipboard.");
    }
  };

  async function restoreFromUrlHash() {
    if (window.location.hash.indexOf("#artifact=") !== 0) return;
    var payload = window.location.hash.slice("#artifact=".length);
    try {
      var dot = payload.indexOf(".");
      var kind = payload.slice(0, dot);
      var bytes = b64UrlToBytes(payload.slice(dot + 1));
      if (kind === "gz" && typeof DecompressionStream !== "undefined") {
        var ds = new DecompressionStream("gzip");
        var w = ds.writable.getWriter();
        w.write(bytes);
        w.close();
        var text = await new Response(ds.readable).text();
        await applyRawAndPreview(text);
      } else if (kind === "b64") {
        await applyRawAndPreview(new TextDecoder().decode(bytes));
      }
    } catch (e) {
      logLine("Could not decode #artifact hash: " + e.message);
    }
  }

  document.querySelectorAll(".tab").forEach(function (btn) {
    btn.onclick = function () {
      document.querySelectorAll(".tab").forEach(function (t) { t.classList.remove("active"); });
      btn.classList.add("active");
      var target = btn.getAttribute("data-tab");
      ["builder", "crud", "soap", "url", "source"].forEach(function (id) {
        $("tab-" + id).classList.toggle("hidden", id !== target);
      });
    };
  });

  $("connectBtn").onclick = function () {
    localStorage.setItem("ai_builder_token", hostTokEl.value.trim());
    checkHostHealth();
    refreshCrudLists();
  };
  $("buildBtn").onclick = runAutonomousBuild;
  $("abortBtn").onclick = function () { if (currentAbort) currentAbort.abort(); };
  $("applySourceBtn").onclick = function () { applyRawAndPreview($("rawSource").value); };
  $("copySourceBtn").onclick = function () {
    if (navigator.clipboard) navigator.clipboard.writeText($("rawSource").value);
  };

  $("crudLoadBtn").onclick = async function () {
    var p = $("crudFilename").value.trim();
    var r = await fetch(getBaseUrl() + "/api/files/" + encodeURIComponent(p).replace(/%2F/g, "/"), { headers: authHeaders() });
    if (r.ok) await applyRawAndPreview(await r.text());
    else logLine("CRUD Read failed: HTTP " + r.status);
  };
  $("crudCreateBtn").onclick = async function () {
    var p = $("crudFilename").value.trim();
    var r = await fetch(getBaseUrl() + "/api/files/" + encodeURIComponent(p).replace(/%2F/g, "/"), {
      method: "POST",
      headers: authHeaders({ "Content-Type": "text/html; charset=utf-8" }),
      body: $("rawSource").value || activeHtml
    });
    logLine("CRUD Create (" + r.status + "): " + (await r.text()));
    refreshCrudLists();
  };
  $("crudSaveBtn").onclick = function () { commitArtifact($("rawSource").value || activeHtml, "manual-save", true); };
  $("crudDeleteBtn").onclick = async function () {
    var p = $("crudFilename").value.trim();
    await LocalStore.del(p);
    var r = await fetch(getBaseUrl() + "/api/files/" + encodeURIComponent(p).replace(/%2F/g, "/"), {
      method: "DELETE",
      headers: authHeaders()
    });
    logLine("CRUD Delete (" + r.status + "): " + (await r.text()));
    refreshCrudLists();
  };
  $("refreshCrudBtn").onclick = refreshCrudLists;
  $("dbSummaryBtn").onclick = async function () {
    var r = await fetch(getBaseUrl() + "/api/db/summary", { headers: authHeaders() });
    logLine("DB Summary: " + (await r.text()));
  };

  $("soapVersion").onchange = updateSoapTemplate;
  $("soapTemplate").onchange = updateSoapTemplate;
  $("soapSendBtn").onclick = async function () {
    var ver = $("soapVersion").value;
    var op = $("soapTemplate").value;
    var ct = ver === "1.2"
      ? 'application/soap+xml; charset=utf-8; action="urn:local:ai:builder:v1/' + op + '"'
      : "text/xml; charset=utf-8";
    var hdrs = authHeaders({ "Content-Type": ct });
    if (ver === "1.1") hdrs["SOAPAction"] = '"urn:local:ai:builder:v1/' + op + '"';
    var r = await fetch(getBaseUrl() + "/soap", { method: "POST", headers: hdrs, body: $("soapReqXml").value });
    $("soapRespXml").value = await r.text();
  };
  $("soapWsdlBtn").onclick = async function () {
    var r = await fetch(getBaseUrl() + "/soap?wsdl");
    $("soapRespXml").value = await r.text();
  };

  $("fetchUrlBtn").onclick = async function () {
    var u = $("fetchUrlInput").value.trim();
    var r = await fetch(getBaseUrl() + "/api/url/fetch", {
      method: "POST",
      headers: authHeaders({ "Content-Type": "application/json" }),
      body: JSON.stringify({ url: u })
    });
    var d = await r.json();
    if (!r.ok) {
      $("urlMeta").textContent = "Blocked/Error: " + (d.error || r.status);
      $("urlBody").value = "";
      return;
    }
    $("urlMeta").textContent = "HTTP " + d.status + " | SHA-256: " + d.sha256.slice(0, 16) + "... | " + d.final_url;
    $("urlBody").value = d.body;
  };

  (async function boot() {
    var mode = await LocalStore.init();
    $("storagePill").textContent = "Storage: " + mode;
    $("storagePill").className = "pill ok";
    updateSoapTemplate();
    checkHostHealth();
    refreshCrudLists();
    await restoreFromUrlHash();
    await applyRawAndPreview(activeHtml);
  })();
})();
</script>
</body>
</html>

```
## Deployment Verification Checklist
Execute these verification steps sequentially inside Termux proot-distro Debian after saving ai_env_sync.sh, ai_host.py, and builder.html into ${LOOP_AI_HOME:-$HOME/_}:
 1. **Relax Android phantom process termination**: On Android 14+, enable **Developer Options → Disable child process restrictions** and reboot before running sustained local GGUF generation.
 2. **Validate environment alignment and GGUF integrity**: Source ~/.bashrc and ai_env_sync.sh, then execute ai doctor and ai test to verify GGUF header magic and clean single-turn exit without hanging.
 3. **Start the local host daemon**: Run python3 ai_host.py inside Debian and copy the generated TOKEN printed at startup (persisted with 0600 permissions in $AI_STATE_DIR/host.token).
 4. **Verify health, DNS-rebinding defense, and WSDL**: Confirm curl -s http://127.0.0.1:8080/health returns {"status":"ok",...}, curl -s -H "Host: evil.example:8080" http://127.0.0.1:8080/health returns HTTP 421, and curl -s "http://127.0.0.1:8080/soap?wsdl" outputs both soap: and soap12: bindings.
 5. **Confirm XXE and SSRF protections**: POST a SOAP envelope containing <!DOCTYPE x [<!ENTITY [span_42](start_span)[span_42](end_span)a "b">]> to /soap (expecting a SOAP Fault without expansion) and POST {"url":"http://100.64.0.1/"} and {"url":"http://[::ffff:127.0.0.1]/"} to /api/url/fetch (expecting HTTP 403).
 6. **Launch the WebKit builder on the same origin**: Open http://127.0.0.1:8080/ in Safari, Chrome, or Android WebView, paste the token, verify SecureContext: Yes and Storage: OPFS (or IndexedDB in Private Browsing), run an autonomous build, and confirm files appear both in the browser UI and via ai db files.
