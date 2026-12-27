# Parvi

**Parvi** is a peer-to-peer (eDonkey/ED2K) client that connects concurrently to multiple eDonkey servers and focuses strictly on **finding, filtering, and downloading video files**.

Repository: [https://github.com/Kybernaatti/Parvi](https://github.com/Kybernaatti/Parvi)

## Why Parvi?

Traditional eDonkey/ED2K clients have grown into bloated general-purpose file managers and chat suites. Parvi strips out the extras:

- **Multi-server connectivity:** Connects in parallel to multiple eDonkey servers so search coverage and source lists do not depend on a single node.
- **Video-only focus:** Indexing, search, and queuing are scoped to video files (e.g., `.mp4`, `.mkv`, `.avi`, `.webm`, `.mov`).
- **Lean workflow:** Built for fast queries, ED2K link handling, and controlled download queues without unnecessary clutter.

## Features

- **Concurrent server connections:** Server list updates, automatic reconnects, and timeout handling.
- **Video-specific filtering:** Filter by size, container/extension, source count, and duplicates.
- **Transfer engine:** Segmented downloads, state persistence, and resume after interruptions.
- **Source & hash verification:** ED2K identifier parsing and integrity checks.

## Architecture (Overview)

1. **Server Manager:** Maintains connections across the eDonkey server list and aggregates search queries.
2. **Video Search & Filter:** Filters responses to video formats and ranks results by availability.
3. **Transfer Scheduler:** Manages active transfers, bandwidth allocation, and peer source lookups.
4. **Storage & State:** Persists partial chunks, metadata, and download history.

## Getting Started

```bash
# Clone the repository
git clone [https://github.com/Kybernaatti/Parvi.git](https://github.com/Kybernaatti/Parvi.git)
cd Parvi

# Run (update to match your runtime environment)
