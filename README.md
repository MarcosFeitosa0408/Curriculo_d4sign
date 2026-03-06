# Curriculo_d4sign
Envindo para a  empresa


# Create a more modern-looking resume PDF with clearer hierarchy and link formatting

from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Table, TableStyle, ListFlowable
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.pagesizes import A4
from reportlab.lib.units import cm
from reportlab.lib import colors

file_path = "/mnt/data/Curriculo_Marcos_Feitosa_Moderno.pdf"

styles = getSampleStyleSheet()

name_style = ParagraphStyle(
    "Name",
    parent=styles["Title"],
    fontSize=22,
    spaceAfter=6
)

contact_style = ParagraphStyle(
    "Contact",
    parent=styles["BodyText"],
    fontSize=10,
    leading=14,
)

section_style = ParagraphStyle(
    "Section",
    parent=styles["Heading2"],
    spaceBefore=14,
    spaceAfter=6
)

text_style = ParagraphStyle(
    "Text",
    parent=styles["BodyText"],
    fontSize=10,
    leading=14
)

elements = []

# Header
elements.append(Paragraph("Marcos Feitosa", name_style))
elements.append(Paragraph("São Paulo – SP | (11) 95224-7141 | marcosfeitosa.analista@gmail.com", contact_style))

elements.append(Paragraph(
'<link href="https://linkedin.com/in/marcosfeitosa-analista">LinkedIn</link>  |  '
'<link href="https://github.com/MarcosFeitosa0408">GitHub</link>  |  '
'<link href="https://marcosfeitosa0408.github.io/site-analista-dados/">Portfólio</link>  |  '
'<link href="https://cosmicdata-reywmdpy.manus.space/">Projetos de Dados</link>', contact_style))

elements.append(Spacer(1,10))

# Summary
elements.append(Paragraph("Resumo Profissional", section_style))
elements.append(Paragraph(
"Profissional em transição para a área de Análise de Dados e Produto, com formação em Análise e Desenvolvimento "
"de Sistemas e MBA em andamento. Experiência prática na criação de dashboards, organização e análise de bases "
"de dados e geração de insights para apoio à tomada de decisão. "
"Forte mentalidade analítica e foco em transformar dados em soluções que melhorem produtos e experiência do usuário.",
text_style))

# Skills Table
elements.append(Paragraph("Competências Técnicas", section_style))

skills_data = [
["Dados", "Tecnologia", "Produto"],
["Excel Avançado", "HTML / CSS", "Análise de Métricas"],
["Power BI", "JavaScript", "Interpretação de Dashboards"],
["SQL / T-SQL", "React", "Levantamento de Requisitos"],
["Python", "Node.js", "Tomada de decisão orientada a dados"],
]

table = Table(skills_data, colWidths=[6*cm,5*cm,6*cm])
table.setStyle(TableStyle([
("GRID",(0,0),(-1,-1),0.5,colors.grey),
("BACKGROUND",(0,0),(-1,0),colors.lightgrey)
]))

elements.append(table)

# Projects
elements.append(Paragraph("Projetos de Análise de Dados", section_style))

proj_list = [
"Criação de dashboards interativos para análise de indicadores de desempenho.",
"Tratamento, limpeza e padronização de dados.",
"Construção de métricas e indicadores para tomada de decisão.",
"Identificação de padrões e análise de desempenho em datasets."
]

elements.append(ListFlowable([Paragraph(i, text_style) for i in proj_list], bulletType="bullet"))

elements.append(Paragraph("Ferramentas: Power BI • Excel • SQL • Python", text_style))

# Web project
elements.append(Paragraph("Projeto Freelance – Desenvolvimento Web", section_style))

web_list = [
"Criação de interfaces web modernas.",
"Integração de dados em aplicações.",
"Desenvolvimento front-end e back-end.",
"Versionamento e organização de código com Git e GitHub."
]

elements.append(ListFlowable([Paragraph(i, text_style) for i in web_list], bulletType="bullet"))
elements.append(Paragraph("Tecnologias: HTML • CSS • JavaScript • React • Node.js", text_style))

# Education
elements.append(Paragraph("Formação", section_style))
elements.append(Paragraph("Análise e Desenvolvimento de Sistemas — Concluído", text_style))
elements.append(Paragraph("MBA — em andamento", text_style))

# Certifications
elements.append(Paragraph("Certificações", section_style))

certs = [
"Inteligência Artificial aplicada a dados",
"Fundamentos de Engenharia de Dados",
"Business Intelligence com Power BI",
"Excel para Análise de Dados",
"Data Science Academy — Análise de Dados"
]

elements.append(ListFlowable([Paragraph(i, text_style) for i in certs], bulletType="bullet"))

doc = SimpleDocTemplate(
    file_path,
    pagesize=A4,
    rightMargin=2*cm,
    leftMargin=2*cm,
    topMargin=2*cm,
    bottomMargin=2*cm
)

doc.build(elements)

file_path


Marcos Feitosa
📍 São Paulo – SP
📞 (11) 95224-7141
📧 marcosfeitosa.analista@gmail.com
🔗 LinkedIn
https://linkedin.com/in/marcosfeitosa-analista
💻 GitHub
https://github.com/MarcosFeitosa0408
🌐 Portfólio
https://marcosfeitosa0408.github.io/site-analista-dados/
📈 Plataforma de análise
https://cosmicdata-reywmdpy.manus.space/

Resumo Profissional
Profissional em transição para a área de Análise de Dados e Produto, com formação em Análise e Desenvolvimento de Sistemas e atualmente cursando MBA.
Possuo experiência prática em análise de dados, construção de dashboards, organização de bases de dados e geração de insights para apoiar decisões estratégicas.
Tenho forte mentalidade analítica, facilidade em interpretar dados e transformar informações em soluções digitais orientadas à experiência do usuário.
Busco atuar como Analista de Produto Júnior ou Analista de Dados Júnior, contribuindo com análise de métricas, interpretação de dados e melhoria contínua de produtos digitais.

Projetos e Experiência Prática
Experiência prática em tratamento, organização e análise de dados, criação de dashboards interativos e construção de indicadores estratégicos para apoiar decisões de negócio.

Projetos de Análise de Dados e Dashboards
Desenvolvimento de dashboards interativos para análise de indicadores e apoio à tomada de decisão.
Atividades realizadas
• Tratamento e padronização de dados
• Limpeza e organização de datasets
• Criação de métricas e indicadores (KPIs)
• Construção de dashboards analíticos
• Análise de desempenho e identificação de padrões
• Organização de dados para visualização
Ferramentas utilizadas
Power BI • Excel • SQL • Python

Projeto Freelance — Desenvolvimento Web
Desenvolvimento de aplicação web utilizando tecnologias modernas.
Atividades realizadas
• Criação de interface web
• Integração de dados
• Desenvolvimento front-end e back-end
• Organização de código em repositórios Git
Tecnologias utilizadas
HTML • CSS • JavaScript • React • Node.js

Competências Principais
Análise de Dados
• Excel Avançado
• Power BI
• SQL / T-SQL
• Python para análise de dados
• Limpeza e transformação de dados
• Análise exploratória de dados
Produto e Negócio
• Análise de métricas
• Interpretação de dashboards
• Levantamento de requisitos
• Estruturação de dados para tomada de decisão
Tecnologia
• HTML
• CSS
• JavaScript
• React
• Node.js
• Git / GitHub

Portfólio de Projetos
📊 Dashboard e Projetos de Dados
https://marcosfeitosa0408.github.io/site-analista-dados/
📈 Plataforma de Análise de Dados
https://cosmicdata-reywmdpy.manus.space/
💻 Repositórios
https://github.com/MarcosFeitosa0408

Formação Acadêmica
🎓 Análise e Desenvolvimento de Sistemas — Concluído
🎓 MBA — em andamento

Certificações e Cursos
• Inteligência Artificial aplicada a dados
• Preditiva — Data Analytic
• Fundamentos de Engenharia de Dados
• Business Intelligence com Power BI
• Excel para Análise de Dados
• Data Science Academy — Análise de Dados

Diferenciais
✔ Mentalidade analítica orientada a dados
✔ Capacidade de transformar dados em insights de negócio
✔ Experiência prática com dashboards e análise de dados
✔ Facilidade em aprender novas tecnologias
✔ Comprometimento com aprendizado contínuo

