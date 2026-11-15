# Kiro

Kiro is an experimental language for code that LLMs generate, review, and maintain. It compiles through Go.

The design treats aggressive simplification as a feature: one obvious syntax, canonical formatting as part of the language, and signatures that spell out effects, fallibility, optionality, and concurrency so a model doesn't have to guess.

```ki
fn handler(req:http.Req) -> R[http.Resp,str] !net {
  return Ok(http.not_found())
}
```

These are design goals, not a measured advantage over existing languages. The repository keeps the research plan, the probes, and the current limitations.

[Kiro on GitHub](https://github.com/tonitienda/kiro-lang)
