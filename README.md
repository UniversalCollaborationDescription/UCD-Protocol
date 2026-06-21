Universal Collaboration Description (UCD) Specification

Version: 0.5.0-draft
Abstract

The Universal Collaboration Description (UCD) is a standardized, editor-agnostic protocol designed to enable real-time, peer-to-peer collaborative editing.

Unlike existing proprietary solutions (e.g., Live Share), UCD decouples the complex logic of decentralized network synchronization (P2P NAT traversal) and conflict resolution (CRDTs) from the user interface. It establishes a standard JSON-RPC 2.0 communication bridge between a "dumb" Editor Client and a "smart" Background Daemon.
1. Architectural Overview

The UCD architecture is strictly bipartite, consisting of two separate processes running on the user's local machine:

    The Client (Editor): The text editor IDE (e.g., VS Code, Neovim, Zed). Its sole responsibilities are capturing user input, displaying text, moving cursors, and speaking JSON-RPC. It knows nothing about networking or CRDTs.
    The Daemon (Core): A background process. It handles the P2P networking stack, manages document state using Conflict-free Replicated Data Types (CRDTs), and relays safe, conflict-free instructions back to the Client.

Transport Layer: The Client and the Daemon communicate via standard JSON-RPC 2.0 over standard input/output streams (stdio).
2. Core Concepts & Data Model

To ensure universal compatibility across editors written in different languages (which may handle string encoding differently, such as UTF-8 in Rust vs. UTF-16 in JavaScript), UCD enforces a strict data model.
2.1 The Coordinate System

    Linear Indexing: UCD does not understand "lines" or "columns". A document is represented as a single, one-dimensional array of characters.
    Zero-Based Code Points: All positional indices (index) MUST be calculated using Unicode Code Points, starting at 0. This guarantees that multi-byte characters (like emojis) are consistently counted as a single position across all environments.

2.2 Document Identifiers

Documents are tracked using a documentId. This is typically the local file URI (e.g., file:///path/to/local/file.rs).
3. JSON-RPC API Reference

All messages MUST conform to the JSON-RPC 2.0 specification.

    Requests require a response (used for state changes like joining a session).
    Notifications do not require a response (used for high-frequency events like typing or cursor movement).

3.1 Session Management
Host a Session

Sent by the Client to initialize a P2P network for a local file.

    Method: session/host (Request)
    Params:
        documentId (string): The local identifier of the file.
        initialText (string): The complete current text of the file.
    Returns:
        ticket (string): A cryptographic, shareable connection string (e.g., ucd://...).

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/host",
  "params": {
    "documentId": "file:///workspace/main.rs",
    "initialText": "fn main() {}"
  }
}

Join a Session

Sent by the Client to connect to a remote session using a provided ticket.

    Method: session/join (Request)
    Params:
        ticket (string): The connection string provided by the host.
    Returns:
        documentId (string): A generated ID for the remote document.
        text (string): The current, fully synchronized text of the remote file.

3.2 Document Synchronization (Text Deltas)

Clients MUST NOT send the entire file payload on every keystroke. Only granular operations (deltas) are transmitted.
Local Insertion

Sent when the local user types into the editor.

    Method: text/insert (Notification)
    Params:
        documentId (string)
        index (integer): The start position of the insertion.
        text (string): The string being inserted.

Local Deletion

Sent when the local user deletes text.

    Method: text/delete (Notification)
    Params:
        documentId (string)
        index (integer): The starting position of the deletion.
        length (integer): The number of code points removed.

Remote Text Change

Sent by the Daemon to the Client. The Daemon has already resolved any P2P conflicts. The Client MUST apply this change exactly as instructed.

    Method: remote/textChange (Notification)
    Params:
        documentId (string)
        type (string): Either "insert" or "delete".
        index (integer)
        text (string, optional): Required if type is "insert".
        length (integer, optional): Required if type is "delete".

    Implementation Note for Clients: When a Client receives a remote/textChange, it MUST silently apply the change to the text buffer. If the index of the remote change is less than or equal to the local user's current cursor position, the Client MUST mathematically offset (shift) the local cursor to maintain its logical position.

3.3 Presence and Cursors

Cursor states are ephemeral and are not stored in the CRDT history. They are broadcasted to active peers in real-time. Clients SHOULD debounce cursor/move notifications (e.g., every 50ms) to prevent stdio flooding.
Local Cursor Movement

    Method: cursor/move (Notification)
    Params:
        documentId (string)
        index (integer): The new position of the local cursor.

Remote Cursor Movement

Sent by the Daemon to notify the Client that a remote peer has moved their cursor.

    Method: remote/cursorMove (Notification)
    Params:
        documentId (string)
        userId (string): A unique identifier for the remote peer.
        userName (string): The display name of the remote peer.
        index (integer): The absolute position of their cursor.
