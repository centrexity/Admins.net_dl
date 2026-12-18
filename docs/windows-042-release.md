# Windows 0.4.2 release

Published immutable artifacts: the immutable fresh installer and notes under `html/desktop/installers/windows-x64/0.4.2/`, and the content-addressed desktop/bootstrap image under `html/desktop/releases/windows-x64/d6c86ffaada1b4f841f1d142085cbfa5ef1ad172c1ef74b7597b6b471a52e4d4/`. This image is byte-identical to the ordinary C bootstrap qualified for live Windows activation and reboot with Hindsight 4.1797547761. New release metadata uses sequence 6 and the existing publisher pin.

Exact native silent installation, protected registration/approval, updater enablement and a normal reboot passed with unchanged identities and keepalives. Public installer/bootstrap hashes, publisher metadata and 206 ranges verify. The stable catalog is now sequence 6 and the canonical downloads page links the verified fresh installer. The signed components and bound uninstaller use the existing dedicated publisher key; its private material is not included. The NSIS container does not carry Windows Authenticode signing. WinGet validation/submission is separate.

This release supports fresh Windows 11 x64 installations. Older pinned updater replacement remains refused: the generic service provider does not yet fence automatic System-account service image handoff. Native C/C++ probes return SERVICE_UNAVAILABLE without enrolling an operation or changing the older service/identity. A focused SDK handoff and native failure evidence are retained in the application workspace.

Keep existing installed devices and their identities intact. A new device-service payload is distinct from replacing the pinned privileged updater. Do not advertise this installer as an older-bootstrap migration.

Publish immutable artifacts before switching the stable catalog, verify public signatures/full hashes/ranges, then update the Windows download link. Preserve previous signed releases and catalog evidence. Existing Linux staging and unrelated repository changes are outside this publication.

The sequence-6 catalog expires at **2026-12-21T00:05:45+00:00**. Refresh it on the trusted signing machine before expiry; retain its release manifest and sequence when only extending catalog validity.

Public verification completed on 2026-12-18 UTC. Artifact commit: `7dd4b98`; catalog/download-link commit: `6e591e4`. No older-bootstrap migration is enabled.
