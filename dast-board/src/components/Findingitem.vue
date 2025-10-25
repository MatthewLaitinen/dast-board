<template>
  <table border="1" style="border-collapse: collapse; width: 100%;">
    <thead>
      <tr style="background-color: #f3f3f3;">
        <th style="padding: 8px;">Title</th>
        <th style="padding: 8px;">Severity</th>
        <th style="padding: 8px;">Source</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, index) in items" :key="index">
        <td style="padding: 8px;">{{ item.title }}</td>
        <td style="padding: 8px;">{{ item.severity }}</td>
        <td style="padding: 8px;">{{ item.source }}</td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
const items = [
  { title: 'Missing config file', severity: 'High', source: 'System' },
  { title: 'Outdated dependency', severity: 'Medium', source: 'NPM Audit' },
  { title: 'Login timeout', severity: 'Low', source: 'Frontend' }
]
</script>
