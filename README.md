# hallmark-streamlit

[Hallmark](https://github.com/Nutlope/hallmark)'s anti-AI-slop design rules, ported to Streamlit apps and dashboards.

Hallmark targets hand-written HTML and CSS. A Streamlit app owns neither its DOM nor its widgets, so `hallmark-streamlit` keeps the rules that still apply, rewrites the ones that need a Streamlit mechanism (`config.toml` theme, one injected stylesheet on `data-testid` selectors, the Python layout, a shared Plotly theme), and drops the landing-page ones. It needs only Python; no Node.

## What's here

| Folder | What it is |
| --- | --- |
| `skills/hallmark` | Hallmark v2.0.0, unchanged, MIT (see its `LICENSE`). Its 50 themes and references are read by the Streamlit skill. |
| `skills/hallmark-streamlit` | The Streamlit port: `SKILL.md`, a Streamlit selector and gate map, Plotly rules, and two standard-library scripts. |

## Install (Claude Code)

Both folders must sit side by side.

```bash
git clone https://github.com/jiatongy-svg/hallmark-streamlit.git
# for every project:
mkdir -p ~/.claude/skills && cp -R hallmark-streamlit/skills/* ~/.claude/skills/
# or for one project only:
mkdir -p <project>/.claude/skills && cp -R hallmark-streamlit/skills/* <project>/.claude/skills/
```

Restart Claude Code (or open a new conversation), then:

```
/hallmark-streamlit audit app.py       # report only
/hallmark-streamlit redesign app.py    # full redesign; say "restyle" or "polish" for lighter depths
```

## Scripts (usable without Claude)

```bash
# deal three themes that fit your app
python skills/hallmark-streamlit/scripts/hs_theme.py deal --prompt "crime dashboard for a city lighting manager"
# print a theme as config.toml + a Python token dict (OKLCH converted to hex)
python skills/hallmark-streamlit/scripts/hs_theme.py tokens almanac
# lint the injected CSS, app copy and theme contrast
python skills/hallmark-streamlit/scripts/hs_lint.py src/style.py --app app.py --config .streamlit/config.toml --contrast
```

Selectors and config keys were checked against Streamlit 1.66.1.

## Credit

Hallmark is by Together AI and the Hallmark contributors, MIT licensed. This port is MIT too.
