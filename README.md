<h2 align="center">About Me </h2>

```python
from typing import Tuple, List, Dict

class Lykkx:
    pass

class Attributes(Lykkx):
    @property
    def life(self) -> Tuple[List[str], int]:
        langs = ['English', 'Polish', 'Russian']
        age   = 21
		
        return langs, age
	
    @property
    def coding(self) -> Tuple[Dict[str, List[str]], List[str], List[str], Dict[str]]:
        langs = {
            'intermediate': ['Go', 'TypeScript', 'C#'],
            'learning'    : ['C', 'C++', 'Assembly', 'Java']
        }
        technologies = {
          'web': [ 'React', 'Next.js', 'Node.js', 'REST APIs', 'WebSockets'],
          'databases': ['PostgreSQL', 'MySQL', 'MongoDB', 'Redis', 'SQLite'],
          'devops': ['Docker', 'Kubernetes', 'RabbitMQ', 'GitHub Actions', 'Linux', 'Nginx']
        }
        specialities  = ['web', 'fullstack', 'automation', 'ai']
        ide           = ['vscode']
        pc            = {
            'MacOS': {
                'macbook air m4': {
                    'processor': 'm4 | 10 cores',
                    'ram'      : '16gb',
                    'gpu'      : 'm4 | 8 cores',
                    'npu'      : 'm4 | 16 cores
                }
            },
            'Windows': {
                'custom': {
                    'processor': 'AMD ryzen 5 5600H | 6 cores',
                    'ram'      : '16gb',
                    'gpu'      : 'nvidia 3050ti | 2560 CUDA cores'
                }
            }
        }

	return langs, technologies, specialities, ide, pc
```


<h2 align="center">⚡ Tech Stack</h2>
<p align="center"><sub>Building products · APIs · infrastructure</sub></p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <h3>⌘ Core</h3>
      <sub>Languages & development</sub><br><br>
      <img src="https://skillicons.dev/icons?i=python,go,ts,cs,cpp,bash&theme=dark&perline=6" />
    </td>
    <td align="center" width="50%">
      <h3>◈ Web & APIs</h3>
      <sub>Modern apps and backend services</sub><br><br>
      <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,bun,vite,graphql&theme=dark&perline=6" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <h3>▤ Data & Messaging</h3>
      <sub>Storage, ORM and message brokers</sub><br><br>
      <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,sqlite,supabase,rabbitmq&theme=dark&perline=6" />
    </td>
    <td align="center" width="50%">
      <h3>⌬ DevOps & Tools</h3>
      <sub>Containers, deployment and workflow</sub><br><br>
      <img src="https://skillicons.dev/icons?i=docker,kubernetes,nginx,linux,githubactions,vscode&theme=dark&perline=6" />
    </td>
  </tr>
</table>
