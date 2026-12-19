---
title: {{ .Title | jsonify }}
url: {{ .Permalink }}
date: {{ .Date.Format "2006-01-02" }}
language: {{ .Language.Locale }}
author: {{ .Params.author | default "Olivier Wulveryck" | jsonify }}
{{- with .Params.summary }}
summary: {{ . | plainify | htmlUnescape | strings.TrimSpace | jsonify }}
{{- end }}
{{- with .Params.tags }}
tags: {{ . | jsonify }}
{{- end }}
{{- with .Translations }}
translations:
{{- range . }}
  - {{ .Language.Locale }}: {{ with .OutputFormats.Get "markdown" }}{{ .Permalink }}{{ else }}{{ .Permalink }}{{ end }}
{{- end }}
{{- end }}
---

# {{ .Title }}

{{ .RawContent }}
