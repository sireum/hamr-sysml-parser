# SysML v2 Parser for HAMR

[![](https://jitpack.io/v/org.sireum/hamr-sysml-parser.svg)](https://jitpack.io/#org.sireum/hamr-sysml-parser)
[![](https://img.shields.io/badge/license-EPL_2.0-brightgreen.svg)](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/blob/master/LICENSE)

This repository holds generated ANTLR v4 grammar and Java parser/lexer from [SysML v2 Pilot Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation).


## Updating to a new SysML v2 or GUMBO release

The files in `src/org/sireum/hamr/sysml/parser` are generated, so do not edit them by hand. In the steps
below, *kekinian* is a clone of [Sireum Kekinian](https://github.com/sireum/kekinian), and `SIREUM_HOME` is
set to its path.

1. **Set the default SysML v2 release in kekinian.** `bin/regen.cmd` checks that it is the release being
   generated. Change the translator's `version` default in
   `hamr/sysml/frontend/jvm/src/main/scala/org/sireum/hamr/sysml/cli.scala`, and make the same change in
   `cli/jvm/src/main/scala/org/sireum/Cli.scala` and `sireum-cli-spec.json` next to it. Then run
   kekinian's `bin/build.cmd`. Skip this step if only GUMBO changed.

2. **Regenerate.** Set `sysmlVersion` (a
   [pilot implementation tag](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation/tags))
   and/or `gumboVersion` (an [aadl-gumbo tag](https://github.com/sireum/aadl-gumbo/tags)) in
   `bin/regen.cmd`, and run it:

   ```bash
   bin/regen.cmd
   ```

   Review the changes to the `.g4` files. They should correspond to the changes in the release's grammars.

3. **Commit the result, then publish it locally.** Run this from the root of this repository:

   ```bash
   bin/publish.cmd
   ```

   It writes to `~/.m2/repository` and names the version after the latest commit, for example
   `20260911.1528.6320233`. Without a new commit, the version has the previous commit's name.

4. **Test it in kekinian.** Put the local version in kekinian's `versions.properties`, run `bin/build.cmd`,
   and run the tests:

   ```properties
   org.sireum%hamr-sysml-parser%=20260911.1528.6320233
   ```

5. **Tag the release, only after all tests pass.** The tag must be on a commit that is on GitHub, so push
   the commit first:

   ```bash
   bin/rtag.sh
   ```

   It creates a tag for the latest commit, for example `4.20260911.6320233`, and pushes it. JitPack builds
   the release from that tag.

6. **Put the new tag in kekinian's `versions.properties`,** in place of the local version from step 4, and
   run `bin/build.cmd` again:

   ```properties
   org.sireum%hamr-sysml-parser%=4.20260911.6320233
   ```
