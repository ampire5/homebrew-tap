# Homebrew tap roadmap

## Available packages

| Package | Stable | Edge | Delivery |
| --- | --- | --- | --- |
| [Loupe](Casks/loupe.rb) | Yes | [loupe@edge](Casks/loupe@edge.rb) | Separate Apple silicon and Intel archives |
| [FrameScrub](Casks/framescrub.rb) | Yes | [framescrub@edge](Casks/framescrub@edge.rb) | Separate Apple silicon and Intel archives |
| [MouseService](Casks/mouseservice.rb) | Yes | — | Universal app with the D100H helper |
| [capsswitch](Formula/capsswitch.rb) | Yes | — | Swift formula and service |

## Release checks

- Match each stable cask URL and SHA-256 to its release asset. Intel and Apple silicon archives can arrive at different times.
- Check that both edge casks still follow successful main builds and that switching channels keeps app preferences.
- For MouseService, verify both executable architectures and reopen the service after upgrading. For capsswitch, check service start and stop.

[Installation and recovery](README.md)
