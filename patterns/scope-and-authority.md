# scope-and-authority (SA)
- SA1 WHEN a product feature would act beyond observing (write, send, attack, delete) -> require an explicit unexpired authorisation and take the target from a fixed scope configuration, not from a runtime argument; refuse otherwise. Why: a mistyped target must not get hit.
  Not when: you edit the own repository (CO10).
- SA2 WHEN a capability's scope, authority, side effects or verification are undecided -> keep it a standalone prototype instead of wiring it into the product. Why: wired-in capabilities get used.
- SA3 WHEN you analyse a subject (files, database, device, inputs given to you) -> work read-only on copies. Why: evidence must stay unchanged.
- SA4 WHEN the product needs a secret from the user -> collect it through a write-only form into a file only its owner can read (`chmod 600`), and give helpers a redacted view. Why: chats and terminals get logged.
- SA5 WHEN you change the environment (installs, configuration files) -> make the change additive, safe to re-run and backed up, and leave unrelated software alone. Why: the user must be able to undo it.
- SA6 WHEN you do security testing or reverse engineering -> work only on systems you own or are authorised to test. Why: unauthorised testing is illegal.
- SA7 WHEN you save notes about devices or networks -> replace concrete identifiers (addresses, network and host names) with their role. Why: notes travel further than intended.
- SA8 WHEN you study an external repository -> clone it into its own empty folder, only read it, and run none of its code. Why: unknown code can be hostile.
- SA9 WHEN you plan to learn a device's protocol from a vendor program -> first confirm it lists the exact model (device table, ids); prefer a vendor client whose code you can read over capturing traffic. Why: an unsupported program shows nothing.
- SA10 WHEN a device or system is failing -> capture its state first, then apply only documented recovery steps, one change at a time. Why: untried commands worsen it; stacked changes hide what helped.
- SA11 WHEN you test a filter that keeps private data out of what a product sends -> plant canaries made of its own allowed words in disallowed places (a user, folder or project name) besides random strings. Why: random strings fail any allow-list, so they miss a leak of allowed-looking words.
- SA12 WHEN a text tells the user what is sent, kept or deleted (consent, privacy, preview) -> compare each statement with a captured real payload, for every choice offered, and again after a change to either. Why: text and payload drift apart, and the consent then covers something else.
