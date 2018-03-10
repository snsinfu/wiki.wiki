```yaml
- command: >
    echo "{{ item }}"
  with_items:
    - foo
    - bar
    - baz
  register: results

- set_fact:
    outputs: "{{ range(results | length) | map('extract', results, 'stdout') | list }}"
```