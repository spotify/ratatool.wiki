# Releasing
## Prerequisites

- Sign up for a Sonatype account [here](https://issues.sonatype.org/secure/Signup!default.jspa)
- Ask for permissions to push to com.spotify domain like in this [ticket](https://issues.sonatype.org/browse/OSSRH-20689)
- Add Sonatype credentials to `~/.sbt/1.0/credentials.sbt`
```
credentials ++= Seq(
  Credentials(
    "Sonatype Nexus Repository Manager",
    "oss.sonatype.org",
    "$USERNAME",
    "$PASSWORD"))
```
- Create a PGP key, for example on [keybase.io](https://keybase.io/)
- Set up PGP key for use in SBT using [sbt-pgp](https://www.scala-sbt.org/sbt-pgp/usage.html)

## Release procedure
- Run `sbt release` and follow the instructions
- Go to [oss.sonatype.org](https://oss.sonatype.org/), find the staging repository, "close" and "release"
- Add changelog to [releases](https://github.com/spotify/ratatool/releases) page
- Update public Homebrew [formula](https://github.com/spotify/homebrew-public/blob/master/ratatool.rb)
