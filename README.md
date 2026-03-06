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
