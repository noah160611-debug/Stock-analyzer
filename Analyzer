# 1. Instala apenas as bibliotecas do aplicativo
!pip install -q streamlit yfinance pandas openpyxl

# 2. Cria o arquivo do aplicativo com a interface estilizada (app_b3.py)
codigo_app = """
import streamlit as st
import yfinance as yf
import pandas as pd
import io

st.set_page_config(page_title="Terminal Fundamentalista B3", page_icon="📈", layout="wide")

st.markdown('''
<style>
    .header-box {
        background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
        padding: 24px 30px;
        border-radius: 14px;
        border-left: 6px solid #10b981;
        color: #f8fafc;
        margin-bottom: 24px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.15);
    }
    .header-title { font-size: 28px; font-weight: 700; margin: 0; color: #ffffff; }
    .header-sub { font-size: 14px; color: #94a3b8; margin-top: 6px; }
    .badge {
        display: inline-block;
        background-color: #10b98122;
        color: #10b981;
        border: 1px solid #10b98155;
        padding: 3px 10px;
        border-radius: 20px;
        font-size: 12px;
        font-weight: 600;
        margin-right: 8px;
    }
    .kpi-card {
        background-color: #1e293b;
        border: 1px solid #334155;
        border-radius: 12px;
        padding: 18px 20px;
        margin-bottom: 14px;
    }
    .kpi-label {
        font-size: 13px;
        color: #94a3b8;
        font-weight: 500;
        margin-bottom: 6px;
        text-transform: uppercase;
        letter-spacing: 0.5px;
    }
    .kpi-value { font-size: 24px; font-weight: 700; color: #f8fafc; }
    .kpi-nd { font-size: 22px; font-weight: 600; color: #64748b; }
</style>
''', unsafe_allow_html=True)

def fmt_br(valor, prefixo="", sufixo="", casas=2):
    if valor is None or pd.isna(valor):
        return "N/D"
    texto = f"{valor:,.{casas}f}".replace(",", "X").replace(".", ",").replace("X", ".")
    return f"{prefixo}{texto}{sufixo}"

def fmt_percentual(valor, ja_em_percentual=False):
    if valor is None or pd.isna(valor):
        return "N/D"
    val_final = valor if (ja_em_percentual or abs(valor) > 1.5) else valor * 100
    return fmt_br(val_final, sufixo="%")

def render_card(coluna, titulo, valor_formatado):
    classe_valor = "kpi-nd" if valor_formatado == "N/D" else "kpi-value"
    coluna.markdown(f'''
        <div class="kpi-card">
            <div class="kpi-label">{titulo}</div>
            <div class="{classe_valor}">{valor_formatado}</div>
        </div>
    ''', unsafe_allow_html=True)

with st.sidebar:
    st.header(" Buscar Ativo")
    if "ticker_selecionado" not in st.session_state:
        st.session_state.ticker_selecionado = "WEGE3"

    ticker_digitado = st.text_input(
        "Digite o código da ação (B3):",
        value=st.session_state.ticker_selecionado
    ).upper().strip()

    st.caption("Atalhos rápidos:")
    cols_atalho = st.columns(3)
    atalhos = ["PETR4", "VALE3", "ITUB4", "WEGE3", "BBAS3", "TAEE11"]
    for i, acao_atalho in enumerate(atalhos):
        if cols_atalho[i % 3].button(acao_atalho, use_container_width=True):
            st.session_state.ticker_selecionado = acao_atalho
            st.rerun()

    st.divider()
    periodo_grafico = st.selectbox(
        "Período do Gráfico:",
        options=["1mo", "3mo", "6mo", "1y", "5y"],
        index=2,
        format_func=lambda x: {"1mo": "1 Mês", "3mo": "3 Meses", "6mo": "6 Meses", "1y": "1 Ano", "5y": "5 Anos"}[x]
    )

ticker_sa = ticker_digitado if ticker_digitado.endswith(".SA") else f"{ticker_digitado}.SA"

with st.spinner(f"Consultando balanços e cotações de {ticker_sa}..."):
    ativo = yf.Ticker(ticker_sa)
    info = ativo.info
    preco_atual = info.get("currentPrice") or info.get("regularMarketPrice")

if preco_atual is None:
    st.error(f"❌ Não encontramos dados para **{ticker_digitado}**. Verifique se o código está correto (ex: PETR4, VALE3).")
else:
    nome_empresa = info.get("longName") or info.get("shortName") or ticker_digitado
    setor = info.get("sector") or "Setor N/D"
    industria = info.get("industry") or "Indústria N/D"

    st.markdown(f'''
        <div class="header-box">
            <div class="header-title">{nome_empresa} ({ticker_digitado.replace('.SA', '')})</div>
            <div class="header-sub">
                <span class="badge">{setor}</span>
                <span>{industria}</span>
            </div>
        </div>
    ''', unsafe_allow_html=True)

    pl = info.get("trailingPE")
    pvp = info.get("priceToBook")
    ev_ebitda = info.get("enterpriseToEbitda")
    dy = info.get("dividendYield")
    roe = info.get("returnOnEquity")
    roa = info.get("returnOnAssets")
    margem_liq = info.get("profitMargins")
    div_patr = info.get("debtToEquity")
    lpa = info.get("trailingEps")
    vpa = info.get("bookValue")

    if lpa is not None and vpa is not None and lpa > 0 and vpa > 0:
        graham = (22.5 * lpa * vpa) ** 0.5
        potencial_graham = ((graham / preco_atual) - 1) * 100
    else:
        graham = None
        potencial_graham = None

    aba1, aba2, aba3 = st.tabs([" Indicadores Fundamentalistas", " Histórico de Preços", "📥 Tabela & Exportar Excel"])

    with aba1:
        st.subheader(" Cotação e Valor Intrínseco")
        c1, c2, c3, c4 = st.columns(4)
        render_card(c1, "Cotação Atual", fmt_br(preco_atual, prefixo="R$ "))
        render_card(c2, "Preço Justo (Graham)", fmt_br(graham, prefixo="R$ "))
        render_card(c3, "Potencial vs Graham", fmt_percentual(potencial_graham, ja_em_percentual=True))
        render_card(c4, "Dividend Yield (12m)", fmt_percentual(dy))

        st.subheader(" Múltiplos de Valuation")
        v1, v2, v3, v4 = st.columns(4)
        render_card(v1, "P/L (Preço / Lucro)", fmt_br(pl))
        render_card(v2, "P/VP (Preço / Valor Patr.)", fmt_br(pvp))
        render_card(v3, "EV / EBITDA", fmt_br(ev_ebitda))
        render_card(v4, "LPA (Lucro por Ação)", fmt_br(lpa, prefixo="R$ "))

        st.subheader(" Rentabilidade e Estrutura")
        r1, r2, r3, r4 = st.columns(4)
        render_card(r1, "ROE (Retorno s/ Patr.)", fmt_percentual(roe))
        render_card(r2, "ROA (Retorno s/ Ativos)", fmt_percentual(roa))
        render_card(r3, "Margem Líquida", fmt_percentual(margem_liq))
        render_card(r4, "Dívida / Patrimônio", fmt_percentual(div_patr, ja_em_percentual=True))

    with aba2:
        hist = ativo.history(period=periodo_grafico)
        if not hist.empty:
            preco_ini = hist["Close"].iloc[0]
            preco_fim = hist["Close"].iloc[-1]
            var_periodo = ((preco_fim / preco_ini) - 1) * 100
            st.metric(
                label=f"Variação no período selecionado ({periodo_grafico})",
                value=fmt_br(preco_fim, prefixo="R$ "),
                delta=fmt_percentual(var_periodo, ja_em_percentual=True)
            )
            st.area_chart(hist["Close"], color="#10b981")
        else:
            st.info("Histórico de cotações indisponível para este período.")

    with aba3:
        dados_tabela = [
            ("Cotação Atual", fmt_br(preco_atual, prefixo="R$ ")),
            ("Preço Justo (Graham)", fmt_br(graham, prefixo="R$ ")),
            ("Potencial Graham", fmt_percentual(potencial_graham, ja_em_percentual=True)),
            ("Dividend Yield", fmt_percentual(dy)),
            ("P/L", fmt_br(pl)),
            ("P/VP", fmt_br(pvp)),
            ("EV/EBITDA", fmt_br(ev_ebitda)),
            ("ROE", fmt_percentual(roe)),
            ("ROA", fmt_percentual(roa)),
            ("Margem Líquida", fmt_percentual(margem_liq)),
            ("Dívida / Patrimônio", fmt_percentual(div_patr, ja_em_percentual=True)),
            ("LPA", fmt_br(lpa, prefixo="R$ ")),
            ("VPA", fmt_br(vpa, prefixo="R$ "))
        ]
        df_export = pd.DataFrame(dados_tabela, columns=["Indicador", "Valor"])
        st.dataframe(df_export, use_container_width=True, hide_index=True)

        buffer = io.BytesIO()
        with pd.ExcelWriter(buffer, engine="openpyxl") as writer:
            df_export.to_excel(writer, sheet_name=ticker_digitado, index=False)

        st.download_button(
            label="📥 Baixar Relatório em Excel (.xlsx)",
            data=buffer.getvalue(),
            file_name=f"analise_{ticker_digitado}.xlsx",
            mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
        )
"""

with open("app_b3.py", "w", encoding="utf-8") as f:
    f.write(codigo_app)

# 3. Inicia o Streamlit e abre usando a janela nativa do próprio Google Colab
import subprocess, time
from google.colab import output

subprocess.Popen([
    "streamlit", "run", "app_b3.py",
    "--server.port", "8501",
    "--server.enableCORS", "false",
    "--server.enableXsrfProtection", "false"
])
time.sleep(3)

print(" Clique no link oficial do Google Colab abaixo para abrir seu painel:")
output.serve_kernel_port_as_window(8501)
