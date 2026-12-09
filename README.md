# Original WAV audio — The Threshing Floor

These are the owner's unchanged 32-bit floating-point WAV masters, stored as immutable 32 MiB maximum pieces to respect GitHub's per-file limit. This separate project site stays below the 1 GB Pages site limit while leaving room for presentations on the main site.

The main website's existing native audio player requests standard WAV byte ranges. Its small service-worker transport retrieves the corresponding bytes from these files. It does not decode, quantize, normalize, resample, re-encode or crossfade audio. Pieces are storage boundaries, not separate songs; playback uses one native audio element per the existing player.

The complete original WAV is reconstructed by concatenating each track's listed pieces in order. Check its byte count and SHA-256 against source-manifest.json. The manifest also records sample rate, bit depth, floating-point format, PCM hash and the ZIP-entry CRC32. Source ZIP is retained by the owner and in the owner's draft upload release.

Public player: https://lattice8844.github.io/ . The original compressed files remain on that site for rollback and unsupported-browser fallback. No player or presentation is implemented in this asset repository.
