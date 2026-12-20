# Submit a library

1. Create `zenox pkg init example` in a separate project. Edit `example/lib.znx`, set a description and version in `example/zenox-pkg.toml` and document the API.
2. Run `zenox vault keygen` in the parent workspace. Keep keys outside the submission. Run `zenox check example/lib.znx`, test with a restricted caller and sign using `zenox pkg publish example`.
3. Submit only the signed manifest and source modules in `libraries/example/`. Add the name, version and sha3_256 under libraries.example in registry-index.json. Include a usage example, license, tests and requested capabilities in the PR.
4. Reviewers verify the signature, source, identity, version and permission boundaries. Updates must keep the same signer. Send security issues privately.
