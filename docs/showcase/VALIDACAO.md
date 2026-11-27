# Validação técnica — 26/11/2026

Tag 1.0.5: 517/517 testes, zero ignorados, zero erros e avisos de build Release. Uma cópia isolada com um teste local adicional passou em 518/518; esse teste não integra a tag. Executável, instalador e pacote de entrega verificados localmente.

Ambiente: Windows 11 x64, destino .NET Framework 4.8, SDK .NET 10.0.401, MSTest 3.1.1, Selenium 4.48.0. Build pontual 26,93 s, testes 8 s; não são métricas de desempenho do produto. Dependências restauradas de cache, sem auditoria remota de advisories.

Cobertura de cenários inclui ciclos, catálogo, identidade, cancelamento, sanitização, organização de arquivos, duplicatas, elegibilidade e transporte HTTP simulado. Ainda preciso repetir o QA autenticado e a validação de instalação. Os tempos do portal foram registrados em setembro de 2026 e não foram medidos novamente nesta auditoria.
