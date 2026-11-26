# ADR 0001 — Roleplay integrations

**Status** Proposed · 2026-11-26 · Based on `ea7ee27`

## Decision

A Butler workspace selects an integration that supplies characters, player personas and
conversations through Kotlin interfaces. The integration owns the meaning of its source
records, their storage and any account or server protocol. Butler owns the screens, the
durable send workflow and the small set of facts those features need to share. Model
generation has its own interface so a library can work with several inference endpoints.

Start with two built-in factories. `JanitorIntegration` uses the existing account, mirror
and hosted generation. `LocalIntegration` lets someone create or import a character, write a
persona, and keep a conversation on the device. It can generate a reply through a
configured endpoint. “SillyTavern-like” here describes that local workflow and the
file formats Butler can already read. Live access to a SillyTavern server would be a
separately registered adapter with its own connection and storage rules.

## Why a transport interface alone leaves Butler coupled

| Existing code | Assumption that reaches the caller |
| --- | --- |
| `AuthGate`, `ButlerApp`, desktop `Main` | The shell follows Supabase session state. Startup resumes a single outbox. |
| `Character`, `CharacterDetail`, `ChatSummary`, `PersonaRepository` | Models build Janitor CDN URLs. A null persona ID selects the account profile. Persona options expose a wire DTO for pronouns. |
| `ChatRepository`, `SendPipeline` | Screens observe Room entities. A chat ID is a server `Long`. History selection uses `serverId != null`. A send posts the user line, generates, posts the reply and selects the main variant. |
| `GenerationEnvelope`, `RoutingTransport` | Even with a custom proxy, Janitor prepares the prompt. Switching a transport still requires profile config and a Janitor chat. |
| `ChatTransfer`, `LorebookStore`, `AccountService.signOut()` | Importing a transcript currently creates a remote chat. Lore bindings use bare chat/persona keys in a device-wide database. Sign-out clears the entire main database. |

## Contracts seen by features

Define the following in a shared `core/integration` package. Both platform shells and
the adapters depend on it. Concrete adapters live in `integration/janitor` and
`integration/local`. Keep these as packages in the shared Kotlin sources initially.
The contract contains domain values and coroutine flows. Room entities, HTTP clients,
Janitor DTOs and file-format fields stay behind it.

The first path from character selection to a transcript uses these interfaces.

```kotlin
interface RoleplayIntegration {
    val id: IntegrationId
    suspend fun open(workspace: WorkspaceId): WorkspaceServices
}

interface WorkspaceServices {
    val access: StateFlow<WorkspaceAccess>
    val characters: CharacterLibrary?
    val personas: PersonaLibrary?
    val conversations: Conversations?
    val chatCreator: ChatCreator?
    val turnDriver: TurnDriver?
    val generator: ReplyGenerator?
}

interface CharacterLibrary {
    fun browse(query: LibraryQuery): Flow<PagingData<CharacterSummary>>
    suspend fun get(id: CharacterId): CharacterDetail
}

interface PersonaLibrary {
    fun observe(): Flow<List<PlayerPersona>>
}

interface Conversations {
    fun list(): Flow<PagingData<ConversationSummary>>
    fun transcript(id: ConversationId): Flow<List<Turn>>
}

interface ChatCreator {
    suspend fun start(character: CharacterId, player: PersonaId): ConversationId
}

interface TurnDriver {
    suspend fun enqueue(command: TurnCommand): PendingTurnId
    suspend fun advance(job: PendingTurn, journal: TurnJournal)
}

interface ReplyGenerator {
    fun generate(request: ReplyRequest): Flow<ReplyEvent>
}
```

- Each resource ID is a distinct type carrying a workspace and an opaque key.
  A workspace is a stable local ID for one integration instance, such as a particular
  Janitor account or a particular local library. Adapters reject foreign refs before
  reading or writing. Display names, filenames and the currently selected workspace
  cannot establish identity.
- A character exposes a name, optional image and whatever definition the source makes
  available. It may have several greetings or a private definition. A persona exposes
  a name and optional description, image and pronouns. Janitor maps its default profile
  to a stable persona ref and translates it back to an omitted wire ID where required.
  Local can create an ordinary first persona during setup. Media refs resolve in their
  workspace to a remote image or an app-managed asset.
- A conversation records its participants and selected persona. A turn has an ordered
  position, a speaker, text and a stable local identity. Replies can have alternatives
  and an explicit selection. The first shared chat screen handles one character and one
  player. Keep per-turn attribution when the player switches persona. The adapter keeps
  private fields alongside the projection and patches only edited fields. A rename
  must preserve card extensions and data Butler does not display.
- `WorkspaceAccess` tells the shell whether to show setup, open the workspace, or open
  cached data while reconnection is pending. Local can be ready on first launch with no
  inference credentials. A missing service omits its feature. Split optional actions into
  narrower interfaces,
  e.g. `CharacterEditor`, `PersonaEditor`, `TranscriptEditor` and `CommunityFeed`.
  An editor takes a typed draft/patch and returns the saved ref. Resolve action availability
  for the actual object and session too (own character, readable definition, permitted
  model). View models and command handlers use the same availability. A read-only
  catalog can supply browsing on its own. A chat can still open when inference needs setup.

## Where the implementations differ

| Responsibility | Janitor workspace | Local workspace |
| --- | --- | --- |
| Open a workspace | Restore the session with `SessionKeeper`. The adapter handles sign-in, OAuth callbacks, refresh and offline access to the mirror; authenticated requests are bound to the workspace owner. | Open the selected device library. Character, persona and transcript editing work offline immediately. |
| Characters and personas | Wrap `CharacterRepository`, `CharacterDetailRepository`, `ProfileRepository` and `PersonaEditing`. Map profile defaults, CDN media, visibility and ownership at the edge. | Store full editable definitions, personas and media locally. `CharacterCard` and `PersonaFormats` supply interchange codecs. Keep source fields needed for editing/export alongside imported values. |
| Conversations | Wrap `ChatRepository` and `ChatRemoteSource`. Map server IDs and the server-seeded greeting. Reconcile the Room mirror on refresh. | Create the chat, chosen greeting and participant refs in one local transaction. Committed local rows are eligible history immediately. `ChatFormats` can supply JSONL import/export. |
| Generation | Build the existing `GenerationEnvelope` inside the adapter. Keep JLLM, HTTP proxy routing, server-stream fallback and character proxy policy there. | Assemble the prompt from the local definition, persona, selected transcript, memory and active lore. Call the configured model endpoint directly. Reuse the direct HTTP/SSE code after extracting it from `HttpGenerationTransport`. |
| Optional features | Expose supported community, publishing, moderation, hosted settings and folder actions, subject to account permissions. | Expose local editors and file import/export. A local library has no public feed or account profile requirement. |

The first release keeps one active Janitor session. For each authenticated request,
including retries and stream reconnects, the adapter obtains the verified account ID
and token from the same session snapshot. It attaches that token only if the ID matches
the workspace owner. An interceptor must not substitute the current token later. No
matching session means no request: pause the job at its checkpoint. This rule does not
require Local to open a Janitor session. Concurrent Janitor logins are out of scope.

The importer hands the selected workspace's writer a draft and, for an imported Local
card, the source JSON document (including the embedded document for PNG cards). Store
that document before projecting it to `CharacterCard`: its V2 writer reconstructs known
fields, not arbitrary extensions. On same-format export, patch the edited fields in the
stored document; do not rebuild it from the draft. Format conversion is a separate export.
For a JSONL file containing only names, bind it to characters and personas chosen in
that workspace. Local commits the import in one transaction. The current JSONL codec
projects spoken lines and skips system lines. Preserve the source when round-trip
fidelity is required and describe the supported subset on export.

## Sending a turn

1. The common send use case resolves the conversation's workspace and calls its
   `TurnDriver.enqueue`. The adapter validates the scoped refs and commits the following
   changes and the job in **one transaction in that workspace's database**. No network
   call precedes commit. Store the mode, player, generator configuration ref, history
   boundary and destination reply ID on the job. Process jobs in enqueue order per
   conversation; changing the visible workspace cannot retarget them.

   | Command | Transcript change on enqueue | Inclusive history boundary |
   | --- | --- | --- |
   | New | Insert the user turn and its reply placeholder. | The inserted user turn. |
   | Alternative | Insert only a new reply variant under the target turn; retain its siblings. | The turn before the target reply group, excluding all its variants (empty history for an opening). |
   | Continue | Reuse the specified reply variant, even if partial; insert no message. | That variant, including its existing text. |

2. The worker calls the workspace's `TurnDriver.advance` for one recoverable step.
   `TurnJournal` records the result and next checkpoint together in Room. Janitor's
   checkpoints track posting the user line, generating, posting or updating the reply,
   and selecting it. Local commits a new user line on enqueue, streams, then finalizes
   the selected reply in Room. A backend that saves both turns in one server call can
   reconcile a single receipt. The worker schedules retries from the saved checkpoint.
   History uses explicit delivery state so local messages qualify as soon as committed.
3. At execution, read eligible selected history in turn order up to the job's saved
   boundary, not the current tail. This includes replies completed by earlier jobs but
   excludes later queued turns and empty placeholders. Continue uses its pinned variant,
   not whichever sibling is now selected. A deleted target or boundary pauses the job;
   never fall back to the tail. Build `ReplyRequest` from this prefix, the job's player,
   mode and request-only context.
   Lore matching consumes domain history and scoped bindings. The generator decides
   how to place lore, memory and instructions in its protocol. Local sends only to its
   configured endpoint, with credentials scoped to it. Janitor credentials and interceptors
   belong to the Janitor client. Preview and writing suggestions must resolve the same
   workspace and context rules as send.
4. The generator emits text, reasoning, metadata and completion. The outbox persists
   progress and the next delivery step. On cancellation or a broken stream it keeps
   partial text. Offer Continue when supported. Resume a finished generation at reply
   persistence. For a non-idempotent Janitor POST, persist a “possibly sent” checkpoint
   **before** dispatch, with the last confirmed server position and the outgoing message
   identity available to the adapter. A crash before recording the receipt leaves the
   outcome unknown, even on attempt zero. Read fresh server history covering that position:
   adopt a uniquely attributable new server row and advance in one local transaction.
   Matching text and a timestamp alone do not establish identity. If the read fails,
   retry the read, not the POST. If neither attribution nor non-delivery can be established,
   pause for user resolution; an empty or truncated tail is not proof of non-delivery.
   Automatic replay requires proof of non-delivery or a backend idempotency key. Adapters translate
   failures into app actions (retry after a delay, reconnect, change settings, or stop).

## Registration, storage and rollout

1. **Start with one Janitor chat.** Register factories by stable integration ID
   in Android Hilt and desktop Dagger (`DesktopModule`). Build the workspace services
   lazily. Persist the integration ID and its settings reference with each workspace ID.
   Resolve that registration on open or recovery. A missing factory or credential pauses
   the affected work. Move character detail, persona selection, chat creation and transcript reading
   behind the contracts together. Keep the existing screens and wire mappings. A third
   integration adds a factory and the ports it supports. Screens resolve services from
   their workspace. The outbox resolves them from the workspace recorded with the job.
2. **Bind data to its owner before enabling a second workspace.** Use one Room database
   per workspace so transcript writes and job checkpoints share a transaction. On
   upgrade, register the existing `butler.db` (v11) in place as the legacy Janitor
   workspace. Preserve chat and message keys, pending jobs, partial text and selections.
   In the Room migration, map confirmed rows from their server IDs and derive the state
   of outstanding rows from the job and stream columns. Retain the Janitor step names as
   driver checkpoints for in-flight jobs. Treat unconfirmed in-flight POST steps as
   possibly sent even without a retry count. Derive mode-specific targets and boundaries
   from legacy message refs and transcript order; hold ambiguous jobs rather than
   guessing a target, boundary or receipt. Open new workspaces
   in separate files. Bind the legacy workspace only to its verified account. If the
   session has expired or ownership is unresolved, retain the data and hold its workers.
3. **Scope all references outside Room.** Carry workspace IDs through saved routes,
   drafts (`LastPlace`), preferences keyed by chat or character, notifications and worker
   entry points. Keep books shared in `lorebooks.db` and namespace the *bindings* by
   workspace and resource type. Migrate old chat, persona and default-profile scopes when their
   Janitor owner can be identified. Keep unresolved legacy bindings for later resolution.
   Record migration progress for preferences and the separate lore database so replay
   after a crash is safe. On sign-out, show the unsent count for that workspace. After
   confirmation, stop and join its workers before clearing its account data.
4. **Move send behind the boundary, then enable Local.** Port the Janitor send steps
   and auxiliary generation callers (suggestions, choices, memory, highlights). Replace
   the shell-wide Supabase gate with workspace selection and adapter-specific setup.
   Android startup, desktop startup and background recovery open only the services
   needed for the addressed workspace. Ship the local editors, transcript and direct
   generator as the first end-to-end check of the contracts.

## Acceptance checks

- Run one contract suite against both adapters using a Janitor test server and a
  temporary local database. Create or import a character and persona, start a chat,
  send, reopen it and read the same speaker, text and selected reply. Verify a read-only
  character opens with its editing actions unavailable.
- Exercise each enqueue mode with a forced transaction rollback (no job or transcript
  changes). On success, Alternative adds only a variant; Continue preserves its ID and
  uses its text even if the selection changes. Queue New A and B before starting the
  worker, restart, and capture both requests: A excludes B; B includes A and A's reply.
- Kill the client after Janitor accepts the first user or reply POST but before the client
  saves the receipt. Restart at attempt zero: a uniquely attributable receipt advances without a
  second POST. Repeat with a failed tail read and with two indistinguishable messages;
  neither case may post again or adopt an arbitrary row.
- Pause an account A job, authenticate B, then resume A's worker. Repeat with the switch
  between request construction and dispatch. No A request may carry B's token. A job
  held for lack of A's session can resume only when A is authenticated again.
- Start Local on Android and desktop with Janitor hosts blocked and no Janitor
  session. Import a card and JSONL, add a persona, edit and reopen offline, then
  generate against a recording model endpoint. Assert the prompt contains the
  selected local data, the transcript excludes injected lore, and Janitor receives
  zero requests from startup through send.
- Import a Local card with an unknown nested extension, rename it, reopen and export
  in the source format. Compare the exported JSON with the input: only the name changed.
- Upgrade a populated v11 fixture with a draft, local lore bindings and an interrupted
  send. Interrupt migration and restart. Exercise identical resource keys in two
  workspaces, switch during a reply and sign out of Janitor. Check that each deep link,
  job and binding resolves to its owner and local work survives. Keep existing envelope, transport,
  variant and file-format fixtures green.

The cost is a workspace lifecycle and explicit mapping at each adapter boundary.
An endpoint selector would leave prompt assembly, identities and writes coupled to
Janitor. Forking the whole chat stack per integration would duplicate the outbox
and its recovery rules. Compiled-in factories let the two implementations establish
the contract before committing to a runtime plugin ABI.
