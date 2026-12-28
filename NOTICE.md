# NOTICE — codEEnum Multi-YouTube

codEEnum Multi-YouTube is a modified version of meetube
(https://github.com/yashoncode/meetube, version 3.9.0, commit
e209d8bcf46d830ca2e6121e366a6d9b9aeb2f5f), which is licensed under the
GNU General Public License v3.0. This modified work is also licensed
under GPL-3.0; see the LICENSE file included with this distribution
(unedited).

Modifications by the codEEnum team, 2026-12-28: rebranding to
codEEnum Multi-YouTube (applicationId com.codeenum.multiyoutube,
version 1.0.0-beta.1), transparent codEEnum launcher icon, English
user interface (Chinese string resources removed), Party watch-together
relay disabled (no codEEnum relay configured; the upstream relay is
never contacted), update channel pointed only at codEEnum releases
(AgentAnam/codEEnum-MultiYouTube), and the MediaServiceCore and
SharedModules components vendored in-tree at their pinned revisions
instead of git submodules.

meetube is built on the SmartTube / NewTube foundation, whose MIT
license notice is retained below exactly as in the source tree
(MediaServiceCore/LICENSE, SharedModules/LICENSE, and
THIRD_PARTY_NOTICES.md):

```
MIT License

Copyright (c) 2020-present yuliskov

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

Other third-party components keep their own licenses; their notices
are in THIRD_PARTY_NOTICES.md and in the source tree and must ship
with every binary copy.

The complete corresponding source code for this release, including
vendored components and build scripts, is available at the matching
release tag:
https://github.com/AgentAnam/codEEnum-MultiYouTube/releases/tag/v1.0.0-beta.1
