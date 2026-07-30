## Hi, I'm Badria Issa 👩‍💻
A Flutter Developer & Web Developer | Learning C++ & Python

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=badriaissa.badriaissa)

```python
class BadriaIssa:

    def __init__(self):
        self.username = 'badriaissa'
        self.name = 'Badria Issa'
        self.position = 'Flutter & Web Developer'
        self.skills = {
            'backend': ['Python', 'C++', 'NodeJS', 'PHP'],
            'frontend': ['HTML', 'CSS', 'JavaScript', 'Flutter'],
            'database': ['MySQL', 'SQLite3', 'PostgreSQL'],
            'tools': ['Git', 'GitHub', 'VS Code'],
            'misc': ['Responsive Design', 'APIs', 'Problem Solving']
        }
        self.interests = ['Mobile Apps', 'Web Development', 'Learning New Languages']

    def __str__(self):
        return f'{self.name} | {self.position}'


if __name__ == '__main__':
    me = BadriaIssa()
    print(me)

