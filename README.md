# nexus-fixture-run-script

Test fixture repository for Nexus XCUITests.

Used to test the one-shot `workspace.run` / exec RPC path in Nexus.

## Usage

The `run.sh` script is the primary fixture target. It prints a unique timestamped output line and exits cleanly — suitable for asserting one-shot execution behavior.
