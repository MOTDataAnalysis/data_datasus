# Termos de Uso de Dados — Nexus Cardiometabólico · Study a thon Dasa Brasil 2026

**Versão 1.0 — novembro de 2026**
**Licenciante:** Precision Data (São Paulo, Brasil) — `support@precisiondata.com.br`

Estes Termos regem o acesso e o uso do conjunto de dados **Nexus Cardiometabólico — Study a thon Dasa Brasil 2026** ("Conjunto"): dados em nível de indivíduo, desidentificados, de pacientes adultos com registros de doenças cardiometabólicas no Sistema Único de Saúde entre 2022 e 2025, preparados pela Precision Data a partir de dados públicos do DATASUS/Ministério da Saúde por meio do *linkage* determinístico da coorte Nexus, para apoiar o **Study a thon Dasa Brasil — 1ª edição** ("Evento"), organizado pela Dasa com o apoio da ABSS, da Precision Data e da Myralis.

Ao marcar a opção de aceite e solicitar os links de download, você ("Licenciado") declara ter lido, compreendido e concordado integralmente com estes Termos. Se você não concorda, não solicite nem utilize o Conjunto.

## 1. Natureza dos dados e da licença

1.1. Os dados-fonte (SIH/SUS e SIA/SUS) são dados administrativos públicos, disponibilizados pelo Ministério da Saúde nos termos da Lei de Acesso à Informação (Lei 12.527/2011) e da Política de Dados Abertos (Decreto 8.777/2016). A Precision Data não reivindica direitos sobre os dados-fonte.

1.2. O Conjunto é uma **obra derivada**: resultado do trabalho de curadoria, *linkage* (metodologia Nexus), seleção da coorte e organização das tabelas realizado pela Precision Data, protegido como base de dados nos termos da Lei 9.610/1998 (art. 7º, XIII). Estes Termos licenciam essa obra derivada.

1.3. O Conjunto contém **registros reais, desidentificados** — não é uma base sintética. As medidas de desidentificação aplicadas incluem, sem se limitar a: remoção de qualquer identificador direto do paciente (Cartão Nacional de Saúde, CEP, data de nascimento completa, número da AIH ou da APAC); substituição do identificador do paciente por um número opaco (`patient_id`) sem correspondência publicada; manutenção apenas do ano de nascimento e da idade em anos inteiros; e remoção da identificação do profissional de saúde. Datas dos atendimentos, município de residência e estabelecimento de saúde são mantidos como na fonte pública.

1.4. A licença é **não exclusiva, gratuita, intransferível, revogável e limitada** às finalidades da Cláusula 2. O acesso ao Conjunto é restrito às pessoas inscritas no Evento (participantes, mentores, avaliadores e organização), identificadas pelo e-mail da inscrição.

## 2. Finalidades permitidas

Você pode usar o Conjunto exclusivamente para:

a) **participar do Evento**: formular a pergunta de pesquisa, analisar os dados e preparar as entregas previstas no edital (evidência com resumo científico e retrato com narrativa), inclusive como mentor, avaliador ou integrante da organização;

b) **apresentar e publicar os resultados agregados** do trabalho feito no Evento (resumos, pôsteres, apresentações, artigos científicos, dashboards), observada a Cláusula 4;

c) **pesquisa e ensino sem fins comerciais** em análise de dados de mundo real, epidemiologia e saúde cardiovascular e metabólica.

## 3. Restrições

É vedado ao Licenciado:

a) **usar o Conjunto para fins comerciais**, incluindo: incorporá-lo a produtos ou serviços vendidos ou licenciados a terceiros; usá-lo em consultoria remunerada; usá-lo para treinar modelos de aprendizado de máquina destinados a uso comercial; ou usá-lo em estudos encomendados por terceiros mediante pagamento;

b) **tentar reidentificar** qualquer indivíduo ou profissional, direta ou indiretamente, inclusive por cruzamento registro a registro (*linkage*) com outras fontes de dados para recuperar informações retiradas do Conjunto, por inferência ou por qualquer outro meio. O uso de dados públicos **agregados** como contexto (por exemplo, população por município ou indicadores do IBGE) é permitido;

c) **redistribuir, republicar, sublicenciar, vender ou disponibilizar** o Conjunto, no todo ou em parte, a terceiros, inclusive por repositórios públicos, plataformas de dados, anexos de publicações ou compartilhamento dos links de download recebidos (os links são pessoais, intransferíveis e expiram em 24 horas). Cada integrante de uma equipe deve aceitar estes Termos e obter a sua própria cópia; integrantes que aceitaram os Termos podem trabalhar sobre uma cópia comum em ambiente restrito à equipe;

d) **enviar os arquivos ou registros individuais a serviços de terceiros que retenham, reutilizem ou tornem públicos os dados recebidos** — por exemplo, assistentes de inteligência artificial de uso público, sites de compartilhamento de arquivos ou repositórios de código abertos. O processamento em ambiente de computação sob controle do Licenciado ou da sua instituição é permitido;

e) usar o Conjunto para **decisão clínica, assistencial ou regulatória** sobre qualquer indivíduo;

f) remover ou alterar avisos de atribuição, versão ou licença que acompanham o Conjunto;

g) usar o Conjunto em violação da legislação aplicável, em especial a Lei Geral de Proteção de Dados Pessoais (Lei 13.709/2018).

## 4. Obrigações do Licenciado

4.1. **Atribuição.** Qualquer material derivado que seja divulgado deve indicar: *"Dados: Nexus Cardiometabólico — Study a thon Dasa Brasil 2026, Precision Data, versão <versão>, sob Termos de Uso de Dados v1.0"* e citar a publicação de referência:

> Oliveira JCB, Sarmento TTR, Rocha DMUP, et al. *Nexus: A Deterministic Linkage Framework for Constructing Longitudinal Real-World Data in Brazil's Public Health System.* Pharmacoepidemiology and Drug Safety. 2026;35(6):e70391. https://doi.org/10.1002/pds.70391

4.2. **Resultados agregados.** Somente resultados agregados podem ser divulgados. O Licenciado deve suprimir ou agrupar células com menos de 10 indivíduos e não deve divulgar registros individuais, trajetórias individuais ou qualquer saída que permita isolar um indivíduo.

4.3. **Limitações declaradas.** O Conjunto é um recorte da coorte Nexus, que reúne pacientes com registros identificáveis nos sistemas ambulatorial de alta complexidade e hospitalar do SUS — uma subpopulação selecionada, que não representa a população brasileira nem todos os usuários do SUS, como documentado em Oliveira et al. (2026). Toda divulgação de resultados deve descrever essa limitação; estimativas de incidência, prevalência ou cobertura populacional só devem ser apresentadas com essa ressalva explícita.

4.4. **Código aberto permitido.** Código, definições de coorte, notebooks e documentação criados pelo Licenciado a partir do Conjunto são de sua titularidade e podem ser publicados sob qualquer licença, desde que **não contenham os dados** nem trechos que permitam reconstruí-los.

4.5. **Segurança da cópia.** O Licenciado deve armazenar o Conjunto em ambiente sob seu controle, com acesso restrito às pessoas que o utilizem para as finalidades da Cláusula 2 e que tenham aceitado estes Termos.

4.6. **Exclusão.** O Licenciado deve excluir todas as cópias do Conjunto até **9 de dezembro de 2027** (doze meses após o encerramento do Evento), ou antes, quando estes Termos terminarem (Cláusula 7) ou mediante solicitação da Precision Data. Quem precisar manter os dados por mais tempo para concluir uma publicação decorrente do Evento deve pedir a extensão por `support@precisiondata.com.br`.

4.7. **Comunicação de incidentes.** O Licenciado deve comunicar à Precision Data (`support@precisiondata.com.br`), em até 72 horas, qualquer suspeita de reidentificação, acesso não autorizado ou uso indevido do Conjunto de que tenha conhecimento.

4.8. **Responsabilidade pelo tratamento.** Ao receber o Conjunto, o Licenciado passa a ser o responsável (controlador) pelo tratamento da sua cópia, nos termos da Lei 13.709/2018, e responde integralmente pelo uso que dela fizer e pelos atos de terceiros a quem der acesso em violação destes Termos.

## 5. Dados pessoais do Licenciado

Para emitir os links de download, a Precision Data registra: o e-mail verificado, a data e hora do aceite destes Termos, a versão e o hash do texto aceito, a finalidade e a instituição ou equipe declaradas (quando informadas), um hash irreversível do endereço IP e a família do navegador, além de quando os links foram emitidos e abertos. Esses registros servem para comprovar o aceite, prevenir abuso e produzir estatísticas de uso; são tratados conforme a Política de Compliance e Tratamento de Dados da Precision Data. A Precision Data não compartilha o seu e-mail com terceiros. Você pode revogar o consentimento para comunicações e solicitar a anonimização dos seus dados a qualquer momento pelo link de descadastro presente nos e-mails ou por `support@precisiondata.com.br` — isso não afeta a validade do aceite já registrado nem as obrigações da Cláusula 4 sobre cópias já baixadas.

## 6. Ausência de garantias e limitação de responsabilidade

6.1. O Conjunto é fornecido **"no estado em que se encontra"** ("as is"), sem garantias de qualquer natureza, expressas ou implícitas, incluindo garantias de exatidão, completude, atualidade, adequação a um fim específico ou ausência de erros. Dados administrativos contêm erros de registro, codificação e cobertura inerentes à fonte; os campos de peso e altura, em particular, são entregues como vieram da origem e exigem tratamento antes de qualquer análise.

6.2. Na máxima extensão permitida pela lei, a Precision Data não responde por quaisquer danos diretos, indiretos, incidentais ou consequentes decorrentes do uso ou da impossibilidade de uso do Conjunto.

## 7. Vigência e rescisão

7.1. Estes Termos vigoram a partir do aceite e enquanto o Licenciado mantiver qualquer cópia do Conjunto, observado o prazo da Cláusula 4.6.

7.2. A licença termina automaticamente em caso de violação de qualquer cláusula. A Precision Data também pode revogá-la mediante comunicação ao e-mail cadastrado por razões legítimas (por exemplo, determinação de autoridade, alteração na base legal dos dados-fonte ou descoberta de risco de reidentificação).

7.3. Ao término, o Licenciado deve excluir todas as cópias do Conjunto em seu poder. Sobrevivem ao término as Cláusulas 3(b), 3(c), 3(d), 4.1, 4.2, 4.3, 4.7, 4.8 e 6.

## 8. Novas versões

A Precision Data pode publicar novas versões do Conjunto e destes Termos. Cada solicitação de download é vinculada à versão dos Termos vigente na data do aceite; o texto aceito é identificado por versão e hash SHA-256 no registro de aceite e no manifesto da release.

## 9. Disposições gerais

9.1. Estes Termos constituem o acordo integral entre as partes sobre o Conjunto e prevalecem sobre qualquer comunicação anterior. Eles não substituem o edital do Evento, que rege a participação e as entregas.

9.2. Para uso comercial, acesso à coorte Nexus completa ou a outras versões dos dados, entre em contato: `support@precisiondata.com.br`.

9.3. Estes Termos são regidos pelas leis da República Federativa do Brasil. Fica eleito o foro da Comarca de São Paulo, SP, para dirimir quaisquer controvérsias, com renúncia a qualquer outro.

---

*Ao marcar "Li e aceito os Termos de Uso de Dados" você confirma o aceite eletrônico desta versão (1.0). O aceite é registrado com data, hora, e-mail verificado e o hash SHA-256 deste texto.*
