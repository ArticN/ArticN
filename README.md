[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=2500&color=39D353&vCenter=true&width=600&lines=%24+whoami;%3E+gabriel+reimberg;%3E+data+analyst+%40+vivo)](https://github.com/ArticN)

### `$ cat about_me.py`

```python
from dataclasses import dataclass, field


@dataclass
class Developer:
    name: str = "Gabriel Reimberg de Paiva"
    role: str = "Data Analyst @ Telefônica Brasil (Vivo)"
    main_language: str = "Python"

    familiar_with: dict = field(default_factory=lambda: {
        "data":      ["Pandas", "NumPy", "SQL"],
        "pipelines": ["ETL / ELT", "Airflow"],
        "ml":        ["scikit-learn"],
        "tooling":   ["Git", "Docker", "Linux"],
        "also_code": ["C", "C#"],
    })

    currently_learning: list = field(default_factory=lambda: [
        "PySpark", "Data Modeling", "Cloud Data Platforms",
    ])

    def status(self) -> str:
        return "building pipelines, breaking things, learning every day"


if __name__ == "__main__":
    print(Developer().status())
```

### `$ git log --stats`

<p>
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=ArticN&show_icons=true&hide_border=true&bg_color=0d1117&title_color=39d353&icon_color=39d353&text_color=c9d1d9" alt="GitHub stats" />
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=ArticN&layout=compact&langs_count=6&hide_border=true&bg_color=0d1117&title_color=39d353&text_color=c9d1d9" alt="Top languages" />
</p>

### `$ ping gabriel`

[LinkedIn](https://www.linkedin.com/in/gabriel-reimberg) · [Email](mailto:gabriel.preimberg@gmail.com)
