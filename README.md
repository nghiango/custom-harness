# Engineering Harness

Phase 0 design proposal. There is no executable yet. Start with the [product and MVP](docs/product-vision.md), [architecture](docs/architecture.md) and [delivery gates](docs/roadmap.md). See [progress](docs/progress.md) for evidence and approval status.

## Review the design

From the workspace root, use Python 3 to check local links and Ruby with Psych to parse the sample inputs. These checks cover documentation structure and YAML syntax only.

```sh
python3 - <<'PY'
from pathlib import Path
import re
files = list(Path('.').rglob('*.md'))
for f in files:
    assert f.read_text().startswith('# '), f
    for link in re.findall(r'\]\(([^)]+)\)', f.read_text()):
        assert (f.parent / link).is_file(), (f, link)
print(len(files), 'documents checked')
PY
ruby -ryaml -e 'samples = File.read("docs/configuration.md").scan(/^```yaml\n(.*?)^```/m).flatten.map { |s| YAML.safe_load(s) }; abort unless samples.size == 2 && samples.all? { |s| s["version"] == 1 }; puts "Two v1 examples parsed"'
```
