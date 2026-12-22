---
layout: playground
example:
  template: |
    raw: {{{specialChars}}}
    html-escaped: {{specialChars}}
    ampersand: {{&specialChars}}
  input:
    specialChars: '& < > " '' ` ='
---
