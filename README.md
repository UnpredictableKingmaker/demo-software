# Service Charge Administration System (Deployment Ready for Render)

from flask import Flask, render_template_string, request
from reportlab.platypus import SimpleDocTemplate, Paragraph, Table, TableStyle
from reportlab.lib.styles import getSampleStyleSheet
from reportlab.lib import colors

app = Flask(__name__)

# ---------------- SAMPLE DATA ----------------
units = [
    {"unit": "A", "floor_area": 120, "occupied": True},
    {"unit": "B", "floor_area": 80, "occupied": True},
    {"unit": "C", "floor_area": 100, "occupied": True},
]

annual_budget = 12000000  # Default ₦

# ---------------- CORE LOGIC ----------------
def compute_service_charge(units, annual_budget):
    occupied_units = [u for u in units if u["occupied"]]
    total_let_area = sum(u["floor_area"] for u in occupied_units)

    results = []
    for u in occupied_units:
        ratio = u["floor_area"] / total_let_area
        annual_charge = round(ratio * annual_budget)
        monthly_charge = round(annual_charge / 12)
        results.append({
            "unit": u["unit"],
            "floor_area": u["floor_area"],
            "annual": annual_charge,
            "monthly": monthly_charge
        })
    return results

# ---------------- PDF GENERATION ----------------
def generate_service_charge_pdf(filename, data, estate_name, year):
    doc = SimpleDocTemplate(filename)
    styles = getSampleStyleSheet()
    elements = []

    elements.append(Paragraph(f"<b>{estate_name}</b>", styles['Title']))
    elements.append(Paragraph(f"Service Charge Statement – {year}", styles['Normal']))
    elements.append(Paragraph("All charges are apportioned on floor area basis.", styles['Normal']))

    table_data = [["Unit", "Floor Area (sqm)", "Annual Charge (₦)", "Monthly Charge (₦)"]]
    for d in data:
        table_data.append([d['unit'], d['floor_area'], f"{d['annual']:,}", f"{d['monthly']:,}"])

    table = Table(table_data, hAlign='LEFT')
    table.setStyle(TableStyle([
        ('BACKGROUND', (0,0), (-1,0), colors.lightgrey),
        ('GRID', (0,0), (-1,-1), 1, colors.black),
        ('ALIGN', (2,1), (-1,-1), 'RIGHT'),
    ]))

    elements.append(table)
    doc.build(elements)

# ---------------- WEB VIEW ----------------
@app.route("/", methods=["GET", "POST"])
def index():
    global annual_budget
    if request.method == "POST":
        annual_budget = int(request.form.get("budget"))
    data = compute_service_charge(units, annual_budget)
    html = """
    <h2>Service Charge Administration System (Demo)</h2>
    <form method='post'>
        <label><b>Annual Service Charge Budget (₦)</b></label><br>
        <input type='number' name='budget' value='{{ budget }}' required><br><br>
        <button type='submit'>Recalculate</button>
    </form>
    <br>
    <a href='/generate_pdf'>Download PDF Statement</a>
    <hr>
    <table border='1' cellpadding='8'>
        <tr><th>Unit</th><th>Floor Area (sqm)</th><th>Annual (₦)</th><th>Monthly (₦)</th></tr>
        {% for d in data %}
        <tr>
            <td>{{ d.unit }}</td>
            <td>{{ d.floor_area }}</td>
            <td>{{ d.annual | string | replace(',',',') }}</td>
            <td>{{ d.monthly | string | replace(',',',') }}</td>
        </tr>
        {% endfor %}
    </table>
    """
    return render_template_string(html, data=data, budget=annual_budget)

@app.route('/generate_pdf')
def generate_pdf():
    data = compute_service_charge(units, annual_budget)
    filename = 'service_charge_statement.pdf'
    generate_service_charge_pdf(filename, data, 'Demo Estate', 2025)
    return f'<h3>PDF Generated: <a href="/{filename}" target="_blank">Download Here</a></h3>'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=10000)
    
