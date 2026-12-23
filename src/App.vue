<script setup>
import { ref, computed, watch } from 'vue'

function readSaved(key, fallback) {
  try { const saved = localStorage.getItem(key); return saved ? JSON.parse(saved) : fallback }
  catch (error) { return fallback }
}

const activeMenu = ref('首页')
const glucose = ref('')
const glucoseType = ref('空腹')
const filterStartDate = ref('')
const filterEndDate = ref('')
const message = ref('')
const followupTitle = ref('')
const followupDate = ref('')
const followupNote = ref('')
const followupMessage = ref('')
const carePlanTitle = ref('')
const carePlanCategory = ref('监测')
const carePlanFrequency = ref('每周记录并复核')
const carePlanNote = ref('')
const carePlanMessage = ref('')
const followupOutcome = ref('')
const followupFeedback = ref('')
const showPatientForm = ref(false)
const patientSearch = ref('')
const newPatient = ref({ name: '', age: 50, type: '2型糖尿病', diagnosisDate: '', height: '', weight: '', hba1c: '', medication: '', allergy: '', phone: '' })

const defaultPatient = {
  id: 'DM2026001', name: '张先生', age: 56, type: '2型糖尿病', phone: '13800000000（虚构）',
  profile: { diagnosisDate: '2022-06', height: '168', weight: '72', hba1c: '', medication: '待补充', allergy: '待补充', medicalHistory: '', complications: '', lastExamDate: '', doctorNotes: '' },
  carePlans: [{ id: 101, title: '规律血糖监测', category: '监测', frequency: '按照医护人员制定的频率', startDate: '2026-12-01', endDate: '', status: '进行中', note: '记录测量时间、数值及相关情况。' }],
  records: [
    { id: 1, time: '今天 08:00', type: '空腹', value: 6.2 },
    { id: 2, time: '昨天 19:00', type: '餐后', value: 8.4 },
    { id: 3, time: '昨天 08:00', type: '空腹', value: 5.8 },
    { id: 4, time: '昨天 22:00', type: '睡前', value: 6.7 },
    { id: 5, time: '昨天 14:30', type: '随机', value: 7.1 }
  ],
  followups: [
    { id: 1, title: '糖尿病定期随访', date: '2027-01-05', note: '了解近期血糖记录及日常管理情况。', status: '待随访' },
    { id: 2, title: '健康教育回访', date: '2026-12-20', note: '提醒规律监测，并记录饮食与运动情况。', status: '进行中' }
  ]
}
const migratedPatient = { ...defaultPatient, carePlans: readSaved('zhihuyunyi_careplans_v1', defaultPatient.carePlans), profile: { ...defaultPatient.profile, ...readSaved('zhihuyunyi_patient_v4', defaultPatient.profile) }, records: readSaved('zhihuyunyi_records_v4', defaultPatient.records), followups: readSaved('zhihuyunyi_followups_v4', defaultPatient.followups) }
const patients = ref(readSaved('zhihuyunyi_patients_v5', [migratedPatient]))
if (!patients.value.length) patients.value = [defaultPatient]
patients.value.forEach(p => { p.profile = { medicalHistory: '', complications: '', lastExamDate: '', doctorNotes: '', diagnosisDate: '', height: '', weight: '', hba1c: '', medication: '待补充', allergy: '待补充', ...(p.profile || {}) }; p.carePlans = Array.isArray(p.carePlans) ? p.carePlans : []; p.activityLog = Array.isArray(p.activityLog) ? p.activityLog : [] })
const activePatientId = ref(readSaved('zhihuyunyi_active_patient_v5', patients.value[0].id))
if (!patients.value.some(p => p.id === activePatientId.value)) activePatientId.value = patients.value[0].id
const currentPatient = computed(() => patients.value.find(p => p.id === activePatientId.value) || patients.value[0])
const patientName = computed(() => currentPatient.value.name)
const patientAge = computed({ get: () => currentPatient.value.age, set: v => { currentPatient.value.age = Number(v) } })
const patientId = computed(() => currentPatient.value.id)
const patientProfile = computed(() => currentPatient.value.profile)
const records = computed(() => currentPatient.value.records)
const followups = computed(() => currentPatient.value.followups)
const filteredRecords = computed(() => records.value.filter(item => {
  if (!filterStartDate.value && !filterEndDate.value) return true
  if (!item.date) return false
  const parsedDate = new Date(item.date)
  if (Number.isNaN(parsedDate.getTime())) return false
  const day = parsedDate.toISOString().slice(0, 10)
  return (!filterStartDate.value || day >= filterStartDate.value) && (!filterEndDate.value || day <= filterEndDate.value)
}))
function clearDateFilter() { filterStartDate.value = ''; filterEndDate.value = '' }
function printHealthReport() { window.print() }

watch(patients, value => localStorage.setItem('zhihuyunyi_patients_v5', JSON.stringify(value)), { deep: true })
watch(activePatientId, value => localStorage.setItem('zhihuyunyi_active_patient_v5', JSON.stringify(value)))

const filteredPatients = computed(() => {
  const q = patientSearch.value.trim().toLowerCase()
  return patients.value.filter(p => !q || p.name.toLowerCase().includes(q) || p.id.toLowerCase().includes(q))
})
function selectPatient(patient) { activePatientId.value = patient.id; message.value = ''; followupMessage.value = '' }
function createPatient() {
  const name = newPatient.value.name.trim()
  if (!name) { followupMessage.value = '请先填写患者姓名。'; return }
  const id = `DM${new Date().getFullYear()}${String(Date.now()).slice(-5)}`
  const patient = {
    id, name, age: Number(newPatient.value.age) || 0, type: newPatient.value.type,
    phone: newPatient.value.phone.trim() || '暂未填写',
    profile: { diagnosisDate: newPatient.value.diagnosisDate, height: newPatient.value.height, weight: newPatient.value.weight, hba1c: newPatient.value.hba1c, medication: newPatient.value.medication || '待补充', allergy: newPatient.value.allergy || '待补充', medicalHistory: '', complications: '', lastExamDate: '', doctorNotes: '' },
    carePlans: [], activityLog: [{ id: Date.now(), date: new Date().toISOString(), title: '建立患者档案', detail: '创建了新的演示患者档案。' }], records: [], followups: []
  }
  patients.value.unshift(patient)
  activePatientId.value = id
  newPatient.value = { name: '', age: 50, type: '2型糖尿病', diagnosisDate: '', height: '', weight: '', hba1c: '', medication: '', allergy: '', phone: '' }
  showPatientForm.value = false
  activeMenu.value = '患者档案'
}
function deletePatient(patient) {
  if (patients.value.length <= 1) { window.alert('至少保留一位患者档案。'); return }
  if (!window.confirm(`确定删除患者“${patient.name}”及其血糖和随访演示数据吗？此操作无法撤销。`)) return
  const index = patients.value.findIndex(p => p.id === patient.id)
  patients.value.splice(index, 1)
  if (activePatientId.value === patient.id) activePatientId.value = patients.value[0].id
}

const pendingFollowups = computed(() => followups.value.filter(item => item.status !== '已完成'))
const overdueFollowups = computed(() => { const today = new Date().toISOString().slice(0, 10); return followups.value.filter(item => item.status !== '已完成' && item.date && item.date < today).length })
const glucoseAlerts = computed(() => {
  const alerts = []
  const thresholds = { '空腹': { low: 3.9, high: 7.0 }, '餐后': { low: 3.9, high: 10.0 }, '睡前': { low: 3.9, high: 10.0 }, '随机': { low: 3.9, high: 10.0 } }
  records.value.forEach(record => {
    const range = thresholds[record.type]
    if (!range || !Number.isFinite(Number(record.value))) return
    if (Number(record.value) < range.low) alerts.push({ id: `glucose-low-${record.id}`, level: 'high', title: `${record.type}血糖记录偏低`, detail: `${record.time}记录为 ${record.value} mmol/L，低于演示关注阈值 ${range.low}。`, action: '血糖监测' })
    else if (Number(record.value) > range.high) alerts.push({ id: `glucose-high-${record.id}`, level: 'warning', title: `${record.type}血糖记录偏高`, detail: `${record.time}记录为 ${record.value} mmol/L，高于演示关注阈值 ${range.high}。`, action: '血糖监测' })
  })
  followups.value.filter(item => item.status !== '已完成' && item.date && item.date < new Date().toISOString().slice(0, 10)).forEach(item => {
    alerts.push({ id: `followup-${item.id}`, level: 'warning', title: '随访计划已逾期', detail: `${item.title} · 计划日期：${item.date}`, action: '随访管理' })
  })
  return alerts.slice(0, 8)
})
const highPriorityAlertCount = computed(() => glucoseAlerts.value.filter(item => item.level === 'high').length)
const bmiValue = computed(() => { const h = Number(patientProfile.value.height) / 100; const w = Number(patientProfile.value.weight); return h > 0 && w > 0 ? (w / (h*h)).toFixed(1) : '--' })
function addActivity(title, detail) { if (!currentPatient.value.activityLog) currentPatient.value.activityLog = []; currentPatient.value.activityLog.unshift({ id: Date.now() + Math.random(), date: new Date().toISOString(), title, detail }); currentPatient.value.activityLog = currentPatient.value.activityLog.slice(0, 80) }
function addCarePlan() { if (!carePlanTitle.value.trim()) { carePlanMessage.value = '请填写管理计划名称。'; return }; currentPatient.value.carePlans.unshift({ id: Date.now(), title: carePlanTitle.value.trim(), category: carePlanCategory.value, frequency: carePlanFrequency.value.trim(), startDate: new Date().toISOString().slice(0,10), endDate: '', status: '进行中', note: carePlanNote.value.trim() }); addActivity('新增健康管理计划', carePlanTitle.value.trim()); carePlanTitle.value = ''; carePlanNote.value = ''; carePlanMessage.value = '管理计划已保存。' }
function toggleCarePlan(plan) { plan.status = plan.status === '已完成' ? '进行中' : '已完成'; addActivity('更新管理计划', `${plan.title}：${plan.status}`) }
function addFollowup() {
  if (!followupTitle.value.trim() || !followupDate.value) { followupMessage.value = '请填写随访事项和计划日期。'; return }
  followups.value.unshift({ id: Date.now(), title: followupTitle.value.trim(), date: followupDate.value, note: followupNote.value.trim() || '暂无备注', status: '待随访', outcome: '', feedback: '', completedAt: '' }); addActivity('新增随访计划', followupTitle.value.trim())
  followupTitle.value = ''; followupDate.value = ''; followupNote.value = ''; followupMessage.value = '随访计划已添加并自动保存。'
}
function completeFollowup(item) { item.status = item.status === '已完成' ? '待随访' : '已完成'; item.completedAt = item.status === '已完成' ? new Date().toISOString() : ''; addActivity(item.status === '已完成' ? '完成随访任务' : '重新开启随访任务', item.title) }
function saveFollowupOutcome(item) { item.outcome = item.outcome || '已完成沟通'; item.feedback = item.feedback || '已记录随访情况'; addActivity('更新随访记录', `${item.title}：${item.outcome}`); followupMessage.value = '随访反馈已保存。' }
const riskAssessment = computed(() => { const alerts = glucoseAlerts.value; const hba1c = Number(patientProfile.value.hba1c); const items = []; if (alerts.some(a => a.level === 'high')) items.push('存在低于演示关注阈值的血糖记录，请核对测量准确性及患者当时情况。'); if (alerts.some(a => a.title.includes('偏高'))) items.push('存在高于演示关注阈值的血糖记录，建议结合测量时段和近期情况复核。'); if (Number.isFinite(hba1c) && hba1c > 0 && hba1c >= 8) items.push('已填写的 HbA1c 数值达到演示关注条件，建议由医护人员结合个体目标复核。'); if (overdueFollowups.value > 0) items.push(`有 ${overdueFollowups.value} 项随访计划逾期。`); if (!records.value.length) items.push('当前没有血糖记录，暂时无法进行血糖变化分析。'); return items.length ? items : ['当前演示规则未发现需要额外提示的项目。仍需结合完整病史及医护人员评估。'] })
const patientTimeline = computed(() => { const rows = []; records.value.forEach(r => rows.push({ id: `r${r.id}`, date: r.date || '', label: `${r.type}血糖 ${r.value} mmol/L`, detail: r.time || '日期未记录', kind: '血糖' })); followups.value.forEach(f => rows.push({ id: `f${f.id}`, date: f.completedAt || `${f.date || ''}T12:00:00`, label: `随访：${f.title}`, detail: f.status, kind: '随访' })); return rows.sort((a,b) => (b.date || '').localeCompare(a.date || '')).slice(0,12) })
function exportFhirBundle() { const p = currentPatient.value; const now = new Date().toISOString(); const resources = [{ resourceType: 'Patient', id: p.id, active: true, name: [{ text: p.name }], birthDate: '', extension: [{ url: 'https://example.org/fhir/StructureDefinition/age', valueInteger: Number(p.age) }], address: [], telecom: p.phone ? [{ system: 'phone', value: p.phone }] : [] }]; p.records.forEach(r => resources.push({ resourceType: 'Observation', id: `glucose-${r.id}`, status: 'final', category: [{ coding: [{ system: 'http://terminology.hl7.org/CodeSystem/observation-category', code: 'vital-signs' }] }], code: { coding: [{ system: 'http://loinc.org', code: '2339-0', display: 'Glucose [Mass/volume] in Blood' }] }, subject: { reference: `Patient/${p.id}` }, effectiveDateTime: r.date || now, valueQuantity: { value: Number(r.value), unit: 'mmol/L', system: 'http://unitsofmeasure.org', code: 'mmol/L' }, note: [{ text: `测量类型：${r.type}` }] })); if (p.profile.hba1c) resources.push({ resourceType: 'Observation', id: `hba1c-${p.id}`, status: 'preliminary', code: { coding: [{ system: 'http://loinc.org', code: '4548-4', display: 'Hemoglobin A1c/Hemoglobin.total in Blood' }], text: '糖化血红蛋白 HbA1c' }, subject: { reference: `Patient/${p.id}` }, valueQuantity: { value: Number(p.profile.hba1c), unit: '%', code: '%' } }); if (p.profile.height) resources.push({ resourceType: 'Observation', id: `height-${p.id}`, status: 'preliminary', code: { coding: [{ system: 'http://loinc.org', code: '8302-2', display: 'Body height' }] }, subject: { reference: `Patient/${p.id}` }, valueQuantity: { value: Number(p.profile.height), unit: 'cm', code: 'cm' } }); if (p.profile.weight) resources.push({ resourceType: 'Observation', id: `weight-${p.id}`, status: 'preliminary', code: { coding: [{ system: 'http://loinc.org', code: '29463-7', display: 'Body weight' }] }, subject: { reference: `Patient/${p.id}` }, valueQuantity: { value: Number(p.profile.weight), unit: 'kg', code: 'kg' } }); if (p.profile.medication && p.profile.medication !== '待补充') resources.push({ resourceType: 'MedicationStatement', id: `medication-${p.id}`, status: 'active', subject: { reference: `Patient/${p.id}` }, medicationCodeableConcept: { text: p.profile.medication }, informationSource: { reference: `Patient/${p.id}` } }); p.followups.forEach(f => { resources.push({ resourceType: 'CarePlan', id: `followup-${f.id}`, status: f.status === '已完成' ? 'completed' : 'active', intent: 'plan', subject: { reference: `Patient/${p.id}` }, description: `${f.title}；${f.note || ''}` }); resources.push({ resourceType: 'Encounter', id: `encounter-${f.id}`, status: f.status === '已完成' ? 'finished' : 'planned', class: { system: 'http://terminology.hl7.org/CodeSystem/v3-ActCode', code: 'AMB', display: 'ambulatory' }, subject: { reference: `Patient/${p.id}` }, period: { start: f.date ? `${f.date}T00:00:00Z` : now }, reasonCode: [{ text: f.title }] }) }); p.carePlans.forEach(c => resources.push({ resourceType: 'CarePlan', id: `plan-${c.id}`, status: c.status === '已完成' ? 'completed' : 'active', intent: 'plan', subject: { reference: `Patient/${p.id}` }, description: `${c.title}；${c.frequency}；${c.note || ''}` })); const bundle = { resourceType: 'Bundle', type: 'collection', timestamp: now, entry: resources.map(resource => ({ fullUrl: `urn:uuid:${resource.resourceType}-${resource.id}`, resource })) }; const blob = new Blob([JSON.stringify(bundle, null, 2)], { type: 'application/fhir+json;charset=utf-8' }); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href = url; a.download = `${p.id}_FHIR_R4演示数据.json`; a.click(); URL.revokeObjectURL(url); addActivity('导出 FHIR R4 数据', `导出 ${resources.length} 项资源`) }
const latestValue = computed(() => filteredRecords.value.length ? filteredRecords.value[0].value : '--')
const averageValue = computed(() => filteredRecords.value.length ? (filteredRecords.value.reduce((sum, item) => sum + item.value, 0) / filteredRecords.value.length).toFixed(1) : '--')
const fastingRecords = computed(() => filteredRecords.value.filter(item => item.type === '空腹').slice().reverse())
const postMealRecords = computed(() => filteredRecords.value.filter(item => item.type === '餐后').slice().reverse())
const sleepRecords = computed(() => filteredRecords.value.filter(item => item.type === '睡前').slice().reverse())
const randomRecords = computed(() => filteredRecords.value.filter(item => item.type === '随机').slice().reverse())
const highestValue = computed(() => filteredRecords.value.length ? Math.max(...filteredRecords.value.map(item => item.value)).toFixed(1) : '--')
const lowestValue = computed(() => filteredRecords.value.length ? Math.min(...filteredRecords.value.map(item => item.value)).toFixed(1) : '--')
function buildChart(items) {
  const chartItems = items.slice(-8); if (!chartItems.length) return { points: '', dots: [] }
  const dots = chartItems.map((item, index) => { const x = chartItems.length === 1 ? 300 : 42 + index * (516 / (chartItems.length - 1)); const y = 178 - (Math.min(Math.max(item.value, 0), 15) / 15) * 145; return { x, y, value: item.value, time: item.time } })
  return { points: dots.map(point => `${point.x},${point.y}`).join(' '), dots }
}
const fastingChart = computed(() => buildChart(fastingRecords.value))
const postMealChart = computed(() => buildChart(postMealRecords.value))
const sleepChart = computed(() => buildChart(sleepRecords.value))
const randomChart = computed(() => buildChart(randomRecords.value))
const typeStatistics = computed(() => ['空腹', '餐后', '睡前', '随机'].map(type => { const items = filteredRecords.value.filter(item => item.type === type); const average = items.length ? (items.reduce((sum, item) => sum + item.value, 0) / items.length).toFixed(1) : '--'; return { type, count: items.length, average } }))
const analysisText = computed(() => {
  if (!filteredRecords.value.length) return '目前还没有血糖数据。录入记录后，系统会分别整理空腹、餐后、睡前和随机测量的数值情况。'
  const summaries = typeStatistics.value.filter(item => item.count > 0).map(item => `${item.type}平均 ${item.average} mmol/L（${item.count} 条记录）`)
  const missing = typeStatistics.value.filter(item => item.count === 0).map(item => item.type)
  let result = `目前已收集 ${filteredRecords.value.length} 条血糖记录。${summaries.join('；')}。`; if (missing.length) result += `目前尚无${missing.join('、')}测量数据。`
  return result + '建议结合测量时间、饮食、运动及用药等信息，由医护人员综合查看；记录数量较少时，不宜据此判断长期控制情况。'
})
function addRecord() {
  const value = Number(glucose.value)
  if (glucose.value === '' || !Number.isFinite(value) || value <= 0 || value > 50) { message.value = '请输入有效的血糖数值'; return }
  records.value.unshift({ id: Date.now(), time: new Date().toLocaleString('zh-CN', { month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit' }), date: new Date().toISOString(), type: glucoseType.value, value })
  addActivity('新增血糖记录', `${glucoseType.value} ${value} mmol/L`); glucose.value = ''; message.value = '记录添加成功！'
}
const importMessage = ref('')
const importBusy = ref(false)
const patientOverview = computed(() => patients.value.map(patient => {
  const list = Array.isArray(patient.records) ? patient.records : []
  const tasks = Array.isArray(patient.followups) ? patient.followups : []
  const today = new Date().toISOString().slice(0, 10)
  const overdue = tasks.filter(item => item.status !== '已完成' && item.date && item.date < today).length
  const low = list.filter(item => Number(item.value) < 3.9).length
  const high = list.filter(item => Number(item.value) > (item.type === '空腹' ? 7 : 10)).length
  const hba1c = Number(patient.profile?.hba1c)
  const hba1cFlag = Number.isFinite(hba1c) && hba1c >= 8
  const pending = tasks.filter(item => item.status !== '已完成').length
  const priority = low * 3 + high + overdue * 2 + (hba1cFlag ? 2 : 0)
  const average = list.length ? (list.reduce((sum, item) => sum + Number(item.value || 0), 0) / list.length).toFixed(1) : '--'
  return { ...patient, recordCount: list.length, pending, overdue, low, high, hba1cFlag, average, priority, state: priority >= 3 ? '优先复核' : priority > 0 ? '持续关注' : '常规管理' }
}).sort((a, b) => b.priority - a.priority))
const doctorOverview = computed(() => ({
  total: patients.value.length,
  priority: patientOverview.value.filter(p => p.state === '优先复核').length,
  followups: patientOverview.value.reduce((sum, p) => sum + p.pending, 0),
  overdue: patientOverview.value.reduce((sum, p) => sum + p.overdue, 0),
  records: patientOverview.value.reduce((sum, p) => sum + p.recordCount, 0)
}))
const trendSummary = computed(() => {
  const values = records.value.slice(0, 14).map(item => Number(item.value)).filter(value => Number.isFinite(value) && value > 0)
  if (values.length < 6) return { ready: false, text: '记录数量不足，建议持续积累同类测量数据后再观察变化。', recent: '--', previous: '--', difference: '--' }
  const recentValues = values.slice(0, Math.min(7, Math.floor(values.length / 2)))
  const previousValues = values.slice(recentValues.length, recentValues.length * 2)
  const recent = recentValues.reduce((a, b) => a + b, 0) / recentValues.length
  const previous = previousValues.reduce((a, b) => a + b, 0) / previousValues.length
  const difference = recent - previous
  const direction = Math.abs(difference) < 0.2 ? '整体接近' : difference > 0 ? '近期均值高于前一组记录' : '近期均值低于前一组记录'
  return { ready: true, text: `${direction}，变化 ${difference > 0 ? '+' : ''}${difference.toFixed(1)} mmol/L。该比较仅用于描述两组记录，不代表临床控制结论。`, recent: recent.toFixed(1), previous: previous.toFixed(1), difference: `${difference > 0 ? '+' : ''}${difference.toFixed(1)}` }
})
function openPatient(patient, target = '患者档案') { activePatientId.value = patient.id; activeMenu.value = target }
function exportFullBackup() {
  const backup = { format: 'zhihuyunyi-demo-backup', version: 1, exportedAt: new Date().toISOString(), activePatientId: activePatientId.value, patients: JSON.parse(JSON.stringify(patients.value)) }
  const blob = new Blob([JSON.stringify(backup, null, 2)], { type: 'application/json;charset=utf-8' }); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href = url; a.download = `智护云医_完整演示备份_${new Date().toISOString().slice(0,10)}.json`; a.click(); URL.revokeObjectURL(url)
  importMessage.value = `完整备份已生成，包含 ${patients.value.length} 位患者的本地演示资料。`
}
function importFullBackup(event) {
  const file = event.target.files?.[0]; if (!file) return
  importBusy.value = true; importMessage.value = '正在检查备份文件…'
  const reader = new FileReader()
  reader.onload = () => {
    try {
      const backup = JSON.parse(String(reader.result || '{}'))
      if (backup.format !== 'zhihuyunyi-demo-backup' || !Array.isArray(backup.patients) || !backup.patients.length) throw new Error('文件格式不正确，或备份中没有患者资料。')
      const valid = backup.patients.every(patient => patient && typeof patient.id === 'string' && typeof patient.name === 'string' && Array.isArray(patient.records) && Array.isArray(patient.followups))
      if (!valid) throw new Error('备份中的患者资料结构不完整，未执行恢复。')
      if (!window.confirm(`备份中包含 ${backup.patients.length} 位患者。恢复将替换当前浏览器中的全部演示患者资料，是否继续？建议先导出当前备份。`)) { importMessage.value = '已取消恢复，当前资料没有变化。'; return }
      const restored = JSON.parse(JSON.stringify(backup.patients)).map(patient => ({ ...patient, profile: { medicalHistory: '', complications: '', lastExamDate: '', doctorNotes: '', diagnosisDate: '', height: '', weight: '', hba1c: '', medication: '待补充', allergy: '待补充', ...(patient.profile || {}) }, carePlans: Array.isArray(patient.carePlans) ? patient.carePlans : [], activityLog: Array.isArray(patient.activityLog) ? patient.activityLog : [] }))
      patients.value = restored
      activePatientId.value = restored.some(patient => patient.id === backup.activePatientId) ? backup.activePatientId : restored[0].id
      addActivity('恢复完整数据备份', `恢复 ${restored.length} 位患者的演示资料`)
      importMessage.value = `恢复成功：已恢复 ${restored.length} 位患者的演示资料。`
    } catch (error) { importMessage.value = `恢复失败：${error.message}` }
    finally { importBusy.value = false; event.target.value = '' }
  }
  reader.onerror = () => { importBusy.value = false; importMessage.value = '备份文件读取失败。'; event.target.value = '' }
  reader.readAsText(file, 'UTF-8')
}
function exportGlucoseCsv() {
  const rows = [['患者编号','患者姓名','测量日期','测量时间','测量类型','血糖值(mmol/L)'], ...records.value.map(r => [patientId.value, patientName.value, r.date || '', r.time || '', r.type || '', r.value])]
  const csv = '\ufeff' + rows.map(row => row.map(value => `"${String(value ?? '').replace(/"/g, '""')}"`).join(',')).join('\r\n')
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8' }); const url = URL.createObjectURL(blob); const a = document.createElement('a'); a.href = url; a.download = `${patientId.value}_血糖记录.csv`; a.click(); URL.revokeObjectURL(url)
  addActivity('导出血糖 CSV', `导出 ${records.value.length} 条记录`); importMessage.value = 'CSV 导出已开始。'
}
function importGlucoseCsv(event) {
  const file = event.target.files?.[0]; if (!file) return
  importBusy.value = true; importMessage.value = '正在读取 CSV 文件…'
  const reader = new FileReader()
  reader.onload = () => {
    try {
      const lines = String(reader.result || '').replace(/^\ufeff/, '').split(/\r?\n/).filter(line => line.trim())
      if (lines.length < 2) throw new Error('文件没有可导入的数据行。')
      const split = line => line.match(/("(?:[^"]|"")*"|[^,]*)(,|$)/g)?.map(cell => cell.replace(/,$/, '').replace(/^"|"$/g, '').replace(/""/g, '"')) || []
      const headers = split(lines[0]).map(v => v.trim().toLowerCase())
      const findIndex = keys => headers.findIndex(h => keys.some(key => h.includes(key)))
      const valueIndex = findIndex(['血糖值', 'value', 'glucose'])
      const typeIndex = findIndex(['测量类型', 'type', '时段'])
      const dateIndex = findIndex(['测量日期', 'date', '日期'])
      const timeIndex = findIndex(['测量时间', 'time', '时间'])
      if (valueIndex < 0) throw new Error('没有找到血糖值列。请使用本系统导出的 CSV 模板。')
      let added = 0
      let skipped = 0
      lines.slice(1).forEach((line, index) => {
        const cells = split(line); const value = Number(cells[valueIndex])
        if (!Number.isFinite(value) || value <= 0 || value > 50) { skipped++; return }
        const type = ['空腹','餐后','睡前','随机'].includes(cells[typeIndex]) ? cells[typeIndex] : '随机'
        const dateText = cells[dateIndex] || ''
        const date = dateText && !Number.isNaN(Date.parse(dateText)) ? new Date(dateText).toISOString() : ''
        const time = cells[timeIndex] || dateText || `CSV 导入第 ${index + 1} 行`
        const duplicate = records.value.some(r => Number(r.value) === value && r.type === type && (r.date || '') === date)
        if (!duplicate) { records.value.push({ id: Date.now() + index + Math.random(), value, type, date, time }); added++ }
        else skipped++
      })
      addActivity('导入血糖 CSV', `新增 ${added} 条记录，跳过 ${skipped} 行`); importMessage.value = `导入完成：新增 ${added} 条记录，跳过 ${skipped} 行无效或重复数据。`
    } catch (error) { importMessage.value = `导入失败：${error.message}` }
    finally { importBusy.value = false; event.target.value = '' }
  }
  reader.onerror = () => { importBusy.value = false; importMessage.value = '文件读取失败，请重试。'; event.target.value = '' }
  reader.readAsText(file, 'UTF-8')
}
function importFhirJson(event) {
  const file = event.target.files?.[0]; if (!file) return
  importBusy.value = true; importMessage.value = '正在解析 FHIR JSON…'
  const reader = new FileReader()
  reader.onload = () => {
    try {
      const bundle = JSON.parse(String(reader.result || '{}'))
      if (bundle.resourceType !== 'Bundle' || !Array.isArray(bundle.entry)) throw new Error('文件不是有效的 FHIR Bundle。')
      const observations = bundle.entry.map(item => item.resource).filter(resource => resource?.resourceType === 'Observation' && resource.valueQuantity && Number.isFinite(Number(resource.valueQuantity.value)))
      let added = 0
      observations.forEach((resource, index) => {
        const codeText = `${resource.code?.text || ''} ${(resource.code?.coding || []).map(c => `${c.code || ''} ${c.display || ''}`).join(' ')}`.toLowerCase()
        const noteText = (resource.note || []).map(note => note.text || '').join(' ')
        const isGlucose = codeText.includes('2339-0') || codeText.includes('glucose') || codeText.includes('血糖')
        if (!isGlucose) return
        const value = Number(resource.valueQuantity.value); if (value <= 0 || value > 50) return
        const typeMatch = noteText.match(/测量类型[：:]\s*(空腹|餐后|睡前|随机)/)
        const type = typeMatch ? typeMatch[1] : '随机'
        const date = resource.effectiveDateTime || ''
        const duplicate = records.value.some(r => Number(r.value) === value && r.type === type && (r.date || '') === date)
        if (!duplicate) { records.value.push({ id: Date.now() + index + Math.random(), value, type, date, time: date ? new Date(date).toLocaleString('zh-CN') : 'FHIR 导入' }); added++ }
      })
      addActivity('导入 FHIR Bundle', `解析 ${observations.length} 项 Observation，新增 ${added} 条血糖记录`)
      importMessage.value = `FHIR 解析完成：识别 ${observations.length} 项 Observation，新增 ${added} 条血糖记录。其他资源暂不自动覆盖患者档案。`
    } catch (error) { importMessage.value = `FHIR 导入失败：${error.message}` }
    finally { importBusy.value = false; event.target.value = '' }
  }
  reader.onerror = () => { importBusy.value = false; importMessage.value = '文件读取失败，请重试。'; event.target.value = '' }
  reader.readAsText(file, 'UTF-8')
}
const menus = ['首页', '医生工作台', '患者档案', '血糖监测', '健康分析', '随访管理', '数据中心']
</script>
<template>
  <div class="app">
  <header class="top-navigation">

  <div class="top-brand">
    <div class="top-brand-icon">医</div>
    <div>
      <h2>智护云医</h2>
      <p>糖尿病智能管理平台</p>
    </div>
  </div>

  <nav class="top-menu">
    <button
      v-for="menu in menus"
      :key="menu"
      class="top-menu-button"
      :class="{ active: activeMenu === menu }"
      @click="activeMenu = menu"
    >
      {{ menu }}
    </button>
  </nav>

  <div class="top-demo">
    <span class="top-demo-dot"></span>
    演示环境
  </div>

</header>
<section v-if="activeMenu === '首页'" class="health-banner">
  <div class="banner-content">
    <div class="banner-tag">SMART DIABETES CARE</div>

    <h1>让血糖管理更智能</h1>

    <p>
      以数据驱动健康管理，
      为基层糖尿病患者提供持续、智能的健康支持。
    </p>

    <div class="banner-bottom">
      <span>智能监测</span>
      <span>健康分析</span>
      <span>科学随访</span>
    </div>
  </div>

  <div class="banner-visual">
    <div class="banner-circle"></div>
    <div class="banner-card">
      <div class="banner-card-title">血糖健康管理</div>
      <div class="banner-number">5.6</div>
      <div class="banner-unit">mmol/L</div>
      <div class="banner-status">健康数据示意</div>
    </div>
  </div>
</section>
    <main class="main">
      <header v-if="activeMenu !== '首页'" class="topbar">
        <div>
          <h1>{{ activeMenu }}</h1>
          <p>智护云医 · 基层糖尿病智能管理平台</p>
        </div>
      </header>

     
<section v-if="activeMenu === '首页'" class="dashboard">


  <div class="home-patient-switcher">
    <div class="home-patient-switcher-copy">
      <span class="home-patient-switcher-kicker">CURRENT PATIENT</span>
      <strong>当前查看患者</strong>
      <small>切换患者后，档案、血糖、分析和随访页面会同步显示该患者的数据。</small>
    </div>
    <div class="home-patient-switcher-control">
      <span class="home-patient-avatar">{{ patientName.slice(0, 1) }}</span>
      <div class="home-patient-select-wrap">
        <select v-model="activePatientId" aria-label="选择当前查看患者">
          <option v-for="patient in patients" :key="patient.id" :value="patient.id">{{ patient.name }}（{{ patient.id }}）</option>
        </select>
        <small>{{ patientName }} · {{ patientAge }} 岁 · {{ currentPatient.type }}</small>
      </div>
    </div>
  </div>


  <div class="section-heading">
    <div>
      <h3>健康数据概览</h3>
      <p>当前演示患者的血糖管理数据</p>
    </div>
    <span class="section-note">实时展示 · 演示数据</span>
  </div>

  <div class="dashboard-stats">

    <div class="metric-card">
      <div class="metric-top">
        <span>管理患者</span>
        <span class="metric-icon blue">♙</span>
      </div>
      <div class="metric-number">{{ patients.length }}</div>
      <div class="metric-bottom">已建立的患者档案</div>
    </div>

    <div class="metric-card">
      <div class="metric-top">
        <span>血糖记录</span>
        <span class="metric-icon teal">▤</span>
      </div>
      <div class="metric-number">{{ records.length }}</div>
      <div class="metric-bottom">累计录入记录</div>
    </div>

    <div class="metric-card">
      <div class="metric-top">
        <span>最近血糖</span>
        <span class="metric-icon purple">⌁</span>
      </div>
      <div class="metric-number">{{ latestValue }} <small>mmol/L</small></div>
      <div class="metric-bottom">最近一次录入数值</div>
    </div>

    <div class="metric-card">
      <div class="metric-top">
        <span>平均血糖</span>
        <span class="metric-icon orange">◷</span>
      </div>
      <div class="metric-number">{{ averageValue }} <small>mmol/L</small></div>
      <div class="metric-bottom">已录入记录的平均值</div>
    </div>

  </div>

  <div class="dashboard-panel daily-task-panel">
    <div class="panel-heading">
      <div><h3>今日管理提醒</h3><p>根据当前演示数据和随访计划自动汇总</p></div>
      <button class="text-button" @click="activeMenu = '随访管理'">管理随访 →</button>
    </div>
    <div class="daily-task-grid">
      <div><span class="task-number">{{ pendingFollowups.length }}</span><strong>待处理随访</strong><small>尚未完成的随访计划</small></div>
      <div><span class="task-number">{{ overdueFollowups }}</span><strong>逾期随访</strong><small>计划日期早于今天</small></div>
      <div><span class="task-number">{{ typeStatistics.filter(item => item.count > 0).length }}/4</span><strong>测量场景覆盖</strong><small>已有记录的测量类型</small></div>
    </div>
    <p class="dashboard-data-note">提醒仅根据本 Demo 中已录入的数据生成；不代表临床风险判断。</p>
  </div>

  <div class="dashboard-panel alert-center-panel">
    <div class="panel-heading">
      <div><h3>智能异常预警中心</h3><p>{{ patientName }} · 根据当前患者已录入的血糖及随访数据生成</p></div>
      <span class="alert-count-badge" :class="{ urgent: highPriorityAlertCount > 0 }">{{ glucoseAlerts.length }} 项待关注</span>
    </div>
    <div v-if="glucoseAlerts.length" class="alert-center-list">
      <div v-for="alert in glucoseAlerts" :key="alert.id" class="alert-center-item" :class="alert.level">
        <span class="alert-center-mark">{{ alert.level === 'high' ? '!' : 'i' }}</span>
        <div class="alert-center-copy"><strong>{{ alert.title }}</strong><small>{{ alert.detail }}</small></div>
        <button class="alert-action-button" @click="activeMenu = alert.action">查看处理</button>
      </div>
    </div>
    <div v-else class="alert-empty-state"><span>✓</span><div><strong>目前没有触发演示预警的记录</strong><small>持续录入血糖和维护随访计划，系统会在符合规则时提示关注。</small></div></div>
    <p class="dashboard-data-note">演示规则：空腹血糖低于 3.9 或高于 7.0 mmol/L；餐后、睡前及随机记录低于 3.9 或高于 10.0 mmol/L；另提示逾期随访。阈值仅用于课程 Demo 展示，不构成诊断或个体化医疗建议。</p>
  </div>

  <div class="dashboard-columns">

    <div class="dashboard-panel">
      <div class="panel-heading">
        <div>
          <h3>最近血糖记录</h3>
          <p>查看最近录入的健康数据</p>
        </div>
        <button class="text-button" @click="activeMenu = '血糖监测'">
          查看全部 →
        </button>
      </div>

      <div v-if="records.length === 0" class="empty-state">
        <div class="empty-icon">▤</div>
        <strong>暂时没有血糖记录</strong>
        <p>录入第一条数据后，这里就会显示记录。</p>
        <button class="dashboard-button" @click="activeMenu = '血糖监测'">
          录入血糖
        </button>
      </div>

      <div v-else class="dashboard-records">
        <div
          v-for="record in records.slice(0, 5)"
          :key="record.id"
          class="dashboard-record"
        >
          <div class="record-indicator"></div>
          <div class="record-description">
            <strong>{{ record.type }}血糖</strong>
            <span>{{ record.time }}</span>
          </div>
          <div class="dashboard-record-value">
            {{ record.value }}
            <small>mmol/L</small>
          </div>
        </div>
      </div>
    </div>

    <div class="dashboard-panel patient-panel">
      <div class="panel-heading">
        <div>
          <h3>患者信息</h3>
          <p>当前患者基本档案</p>
        </div>
        <span class="patient-badge">{{ currentPatient.type }}</span>
      </div>

      <div class="patient-profile">
        <div class="patient-avatar">患</div>
        <div>
          <h4>{{ patientName }}</h4>
          <span>患者编号：{{ patientId }}</span>
        </div>
      </div>

      <div class="patient-details">
        <div>
          <span>年龄</span>
          <strong>{{ patientAge }} 岁</strong>
        </div>
        <div>
          <span>疾病类型</span>
          <strong>{{ currentPatient.type }}</strong>
        </div>
      </div>

      <button
        class="dashboard-button full-button"
        @click="activeMenu = '患者档案'"
      >
        查看完整患者档案 →
      </button>
    </div>

  </div>

  <div class="ai-dashboard-panel">
    <div class="ai-icon">✧</div>
    <div class="ai-content">
      <div class="ai-title">
        <h3>智能健康辅助分析</h3>
        <span>RULES + TREND</span>
      </div>
      <p>
        系统根据已录入的血糖数据，使用规则提示与趋势对比辅助整理健康管理信息。
        建议患者按照医护人员制定的计划定期监测血糖。
      </p>
      <small>本功能为课程项目演示，不提供医疗诊断或治疗建议。</small>
    </div>
  </div>

</section>

      <section v-else-if="activeMenu === '医生工作台'" class="content-section">
        <div class="page-header"><div><h2>医生工作台</h2><p>集中查看患者管理概况、待处理事项与需要优先复核的演示数据</p></div><span class="analysis-demo-tag">多患者管理视图</span></div>
        <div class="analysis-summary-grid doctor-kpi-grid">
          <div class="analysis-summary-card"><span>管理患者</span><strong>{{ doctorOverview.total }}</strong><small>份患者档案</small></div>
          <div class="analysis-summary-card"><span>优先复核</span><strong>{{ doctorOverview.priority }}</strong><small>规则提示患者</small></div>
          <div class="analysis-summary-card"><span>待处理随访</span><strong>{{ doctorOverview.followups }}</strong><small>尚未完成任务</small></div>
          <div class="analysis-summary-card"><span>逾期随访</span><strong>{{ doctorOverview.overdue }}</strong><small>需核对安排</small></div>
        </div>
        <div class="doctor-workbench-grid">
          <div class="panel"><div class="panel-heading"><div><h3>患者管理队列</h3><p>按演示规则提示数量排序，不等同于临床风险分级</p></div><button class="add-button" @click="activeMenu = '患者档案'">管理患者</button></div>
            <div class="doctor-patient-list"><div v-for="patient in patientOverview" :key="patient.id" class="doctor-patient-row"><div class="patient-list-avatar">{{ patient.name.slice(0,1) }}</div><div class="doctor-patient-main"><strong>{{ patient.name }} <small>{{ patient.id }}</small></strong><span>{{ patient.type }} · {{ patient.age }} 岁 · {{ patient.recordCount }} 条血糖记录</span><small>待随访 {{ patient.pending }} 项 · 逾期 {{ patient.overdue }} 项 · 平均记录值 {{ patient.average }} mmol/L</small></div><span class="doctor-state-pill" :class="patient.state === '优先复核' ? 'priority' : patient.state === '持续关注' ? 'watch' : ''">{{ patient.state }}</span><button class="text-button" @click="openPatient(patient)">查看档案</button></div><div v-if="!patientOverview.length" class="empty-state">暂无患者档案。</div></div>
          </div>
          <div class="panel doctor-side-panel"><div class="panel-heading"><div><h3>工作概览</h3><p>全体患者汇总</p></div></div><div class="doctor-quick-stat"><span>血糖记录总数</span><strong>{{ doctorOverview.records }}</strong></div><div class="doctor-quick-stat"><span>待处理随访</span><strong>{{ doctorOverview.followups }}</strong></div><div class="doctor-quick-stat"><span>逾期随访</span><strong>{{ doctorOverview.overdue }}</strong></div><div class="doctor-shortcuts"><button class="dashboard-button" @click="activeMenu = '随访管理'">进入随访管理</button><button class="dashboard-button" @click="activeMenu = '数据中心'">进入数据中心</button></div></div>
        </div>
        <div class="panel"><div class="panel-heading"><div><h3>优先处理事项</h3><p>根据当前演示数据自动整理</p></div></div><div v-if="patientOverview.some(p => p.priority > 0)" class="doctor-alert-list"><div v-for="patient in patientOverview.filter(p => p.priority > 0)" :key="patient.id" class="doctor-alert-row"><span class="doctor-alert-symbol">!</span><div><strong>{{ patient.name }} · {{ patient.state }}</strong><p>{{ patient.low ? `低于演示关注阈值记录 ${patient.low} 条；` : '' }}{{ patient.high ? `高于演示关注阈值记录 ${patient.high} 条；` : '' }}{{ patient.overdue ? `逾期随访 ${patient.overdue} 项；` : '' }}{{ patient.hba1cFlag ? 'HbA1c 填写值达到演示关注条件。' : '' }}</p></div><button class="alert-action-button" @click="openPatient(patient, '健康分析')">查看分析</button></div></div><div v-else class="alert-empty-state"><span>✓</span><div><strong>当前没有触发优先复核规则的患者</strong><small>仍需医护人员按实际情况定期查看所有患者。</small></div></div></div>
        <div class="analysis-caution">工作台的优先级由演示规则计算，仅用于展示工作流，不构成诊断、临床风险分层或治疗决策。实际应用需由医护人员审核。</div>
      </section>

      <section v-else-if="activeMenu === '患者档案'">
        <div class="panel patient-management-panel">
          <div class="panel-heading"><div><h3>患者管理中心</h3><p>管理已建档患者，选择患者查看独立健康档案</p></div><button class="add-button" @click="showPatientForm = !showPatientForm">{{ showPatientForm ? '收起表单' : '+ 新增患者' }}</button></div>
          <div v-if="showPatientForm" class="new-patient-form">
            <h4>建立患者档案</h4>
            <div class="patient-create-grid">
              <label>患者姓名 *<input v-model="newPatient.name" placeholder="请输入姓名" /></label>
              <label>年龄<input v-model="newPatient.age" type="number" min="1" max="120" /></label>
              <label>疾病类型<select v-model="newPatient.type"><option>2型糖尿病</option><option>1型糖尿病</option><option>其他糖尿病类型</option></select></label>
              <label>联系电话<input v-model="newPatient.phone" placeholder="选填" /></label>
            </div>
            <button class="add-button" @click="createPatient">保存并建立档案</button>
            <p class="profile-save-hint">新患者会自动获得独立的血糖记录和随访空间，初始为空，不会复制其他患者的数据。</p>
          </div>
          <div class="patient-list-toolbar"><strong>患者列表（{{ patients.length }}）</strong><input v-model="patientSearch" placeholder="搜索姓名或患者编号" /></div>
          <div class="patient-list-grid">
            <button v-for="patient in filteredPatients" :key="patient.id" class="patient-list-card" :class="{ selected: patient.id === activePatientId }" @click="selectPatient(patient)">
              <span class="patient-list-avatar">{{ patient.name.slice(0, 1) }}</span><span class="patient-list-info"><strong>{{ patient.name }}</strong><small>{{ patient.id }} · {{ patient.age }} 岁</small></span><span class="patient-list-state">{{ patient.id === activePatientId ? '当前查看' : '查看档案' }}</span>
            </button>
            <div v-if="!filteredPatients.length" class="empty-state">没有找到符合条件的患者。</div>
          </div>
        </div>
        <div class="panel">
          <div class="panel-heading"><div><h3>患者基本档案</h3><p>当前选中：{{ patientName }}（{{ patientId }}）</p></div><button class="delete-patient-button" @click="deletePatient(currentPatient)">删除当前演示患者</button></div>

          <div class="patient-record-hero">
            <div class="patient-record-avatar">{{ patientName.slice(0, 1) }}</div>
            <div class="patient-record-identity">
              <span class="patient-record-kicker">PATIENT PROFILE</span>
              <h2>{{ patientName }}</h2>
              <p>患者编号：{{ patientId }}</p>
            </div>
            <span class="patient-record-status">随访管理中</span>
          </div>

          <div class="patient-record-section-title">
            <h4>基本信息</h4>
            <span>患者健康档案</span>
          </div>

          <div class="patient-info">
            <div class="patient-info-item">
              <span>患者姓名</span>
              <strong>{{ patientName }}</strong>
            </div>
            <div class="patient-info-item">
              <span>年龄</span>
              <strong>{{ patientAge }} 岁</strong>
            </div>
            <div class="patient-info-item">
              <span>疾病类型</span>
              <strong>{{ currentPatient.type }}</strong>
            </div>
            <div class="patient-info-item">
              <span>管理状态</span>
              <strong>随访管理中</strong>
            </div>
            <div class="patient-info-item">
              <span>联系电话</span>
              <strong>{{ currentPatient.phone }}</strong>
            </div>
          </div>

          <div class="patient-record-section-title"><h4>补充健康信息</h4><span>可编辑 · 演示资料</span></div>
          <div class="profile-edit-grid">
            <label>确诊时间<input v-model="patientProfile.diagnosisDate" type="month" /></label>
            <label>身高（cm）<input v-model="patientProfile.height" type="number" min="1" placeholder="请输入身高" /></label>
            <label>体重（kg）<input v-model="patientProfile.weight" type="number" min="1" step="0.1" placeholder="请输入体重" /></label>
            <label>BMI（自动计算）<input :value="bmiValue" readonly /></label>
            <label>糖化血红蛋白 HbA1c（%）<input v-model="patientProfile.hba1c" type="number" min="0" max="30" step="0.1" placeholder="有化验结果时填写" /></label>
            <label>当前用药<input v-model="patientProfile.medication" placeholder="待补充" /></label>
            <label class="profile-wide">过敏史<input v-model="patientProfile.allergy" placeholder="待补充" /></label>
          </div>
          <p class="profile-save-hint">信息会自动保存在当前浏览器中。HbA1c 需根据真实化验结果填写，不会由血糖记录推算。</p>
          <div class="patient-record-section-title"><h4>病史与临床补充</h4><span>由医护人员核实后填写</span></div>
          <div class="profile-edit-grid">
            <label>既往病史<input v-model="patientProfile.medicalHistory" placeholder="例如：既往疾病及重要病史" /></label>
            <label>相关并发症<input v-model="patientProfile.complications" placeholder="例如：暂无记录 / 待评估" /></label>
            <label>最近检查日期<input v-model="patientProfile.lastExamDate" type="date" /></label>
            <label class="profile-wide">医生备注<textarea v-model="patientProfile.doctorNotes" rows="3" placeholder="记录需要持续关注的事项"></textarea></label>
          </div>
          <div class="fhir-export-row"><div><strong>FHIR R4 数据导出</strong><small>将当前患者资料、血糖观察值及管理计划整理为 FHIR Bundle JSON 演示文件。</small></div><button class="add-button" @click="exportFhirBundle">导出 FHIR R4</button></div>

          <div class="notice">
            以上为虚构患者资料，仅供课程项目演示。
          </div>
        </div>
      </section>

      <section v-else-if="activeMenu === '血糖监测'">
        <div class="panel">
          <h3>血糖数据录入</h3>

          <div class="form-group">
            <label>血糖数值（mmol/L）</label>
            <input
              v-model="glucose"
              type="number"
              placeholder="例如：6.5"
            />
          </div>

          <div class="form-group">
            <label>测量类型</label>
            <select v-model="glucoseType">
              <option>空腹</option>
              <option>餐后</option>
              <option>睡前</option>
              <option>随机</option>
            </select>
          </div>

          <button class="add-button" @click="addRecord">
            保存血糖记录
          </button>

          <p class="message">{{ message }}</p>
        </div>

        <div class="panel glucose-history-panel">
          <div class="record-filter-bar">
            <div><strong>记录日期筛选</strong><small>仅筛选带有完整日期的新录入记录；历史迁移数据不含精确日期时会暂不参与日期筛选。</small></div>
            <label>开始日期<input v-model="filterStartDate" type="date" /></label>
            <label>结束日期<input v-model="filterEndDate" type="date" /></label>
            <button class="filter-clear-button" @click="clearDateFilter">清除筛选</button>
          </div>
          <div class="chart-panel-heading">
            <div>
              <h3>血糖历史趋势</h3>
              <p>按测量类型分别查看，避免把不同测量时段混在一起比较</p>
            </div>
            <span class="chart-unit">mmol/L</span>
          </div>

          <div class="glucose-chart-grid">
            <div class="glucose-chart-card">
              <div class="glucose-chart-title"><span class="chart-dot fasting-dot"></span><strong>空腹血糖</strong><small>{{ fastingRecords.length }} 条记录</small></div>
              <div v-if="fastingRecords.length" class="chart-wrap">
                <svg viewBox="0 0 600 215" role="img" aria-label="空腹血糖趋势折线图">
                  <line v-for="lineY in [33, 81, 129, 178]" :key="lineY" x1="42" :y1="lineY" x2="558" :y2="lineY" class="chart-grid-line" />
                  <polyline v-if="fastingChart.dots.length > 1" :points="fastingChart.points" class="fasting-line" />
                  <circle v-for="(point, index) in fastingChart.dots" :key="index" :cx="point.x" :cy="point.y" r="5" class="fasting-point" />
                  <text v-for="(point, index) in fastingChart.dots" :key="'f'+index" :x="point.x" :y="point.y - 12" text-anchor="middle" class="chart-value-label">{{ point.value }}</text>
                </svg>
              </div>
              <div v-else class="chart-empty">录入空腹血糖后，这里会显示趋势。</div>
              <div class="chart-footnote">按测量记录顺序 · 最近最多 8 条</div>
            </div>

            <div class="glucose-chart-card">
              <div class="glucose-chart-title"><span class="chart-dot postmeal-dot"></span><strong>餐后血糖</strong><small>{{ postMealRecords.length }} 条记录</small></div>
              <div v-if="postMealRecords.length" class="chart-wrap">
                <svg viewBox="0 0 600 215" role="img" aria-label="餐后血糖趋势折线图">
                  <line v-for="lineY in [33, 81, 129, 178]" :key="lineY" x1="42" :y1="lineY" x2="558" :y2="lineY" class="chart-grid-line" />
                  <polyline v-if="postMealChart.dots.length > 1" :points="postMealChart.points" class="postmeal-line" />
                  <circle v-for="(point, index) in postMealChart.dots" :key="index" :cx="point.x" :cy="point.y" r="5" class="postmeal-point" />
                  <text v-for="(point, index) in postMealChart.dots" :key="'p'+index" :x="point.x" :y="point.y - 12" text-anchor="middle" class="chart-value-label">{{ point.value }}</text>
                </svg>
              </div>
              <div v-else class="chart-empty">录入餐后血糖后，这里会显示趋势。</div>
              <div class="chart-footnote">按测量记录顺序 · 最近最多 8 条</div>
            </div>

            <div class="glucose-chart-card">
              <div class="glucose-chart-title"><span class="chart-dot sleep-dot"></span><strong>睡前血糖</strong><small>{{ sleepRecords.length }} 条记录</small></div>
              <div v-if="sleepRecords.length" class="chart-wrap">
                <svg viewBox="0 0 600 215" role="img" aria-label="睡前血糖趋势折线图">
                  <line v-for="lineY in [33, 81, 129, 178]" :key="lineY" x1="42" :y1="lineY" x2="558" :y2="lineY" class="chart-grid-line" />
                  <polyline v-if="sleepChart.dots.length > 1" :points="sleepChart.points" class="sleep-line" />
                  <circle v-for="(point, index) in sleepChart.dots" :key="index" :cx="point.x" :cy="point.y" r="5" class="sleep-point" />
                  <text v-for="(point, index) in sleepChart.dots" :key="'s'+index" :x="point.x" :y="point.y - 12" text-anchor="middle" class="chart-value-label">{{ point.value }}</text>
                </svg>
              </div>
              <div v-else class="chart-empty">录入睡前血糖后，这里会显示趋势。</div>
              <div class="chart-footnote">按测量记录顺序 · 最近最多 8 条</div>
            </div>

            <div class="glucose-chart-card">
              <div class="glucose-chart-title"><span class="chart-dot random-dot"></span><strong>随机血糖</strong><small>{{ randomRecords.length }} 条记录</small></div>
              <div v-if="randomRecords.length" class="chart-wrap">
                <svg viewBox="0 0 600 215" role="img" aria-label="随机血糖趋势折线图">
                  <line v-for="lineY in [33, 81, 129, 178]" :key="lineY" x1="42" :y1="lineY" x2="558" :y2="lineY" class="chart-grid-line" />
                  <polyline v-if="randomChart.dots.length > 1" :points="randomChart.points" class="random-line" />
                  <circle v-for="(point, index) in randomChart.dots" :key="index" :cx="point.x" :cy="point.y" r="5" class="random-point" />
                  <text v-for="(point, index) in randomChart.dots" :key="'r'+index" :x="point.x" :y="point.y - 12" text-anchor="middle" class="chart-value-label">{{ point.value }}</text>
                </svg>
              </div>
              <div v-else class="chart-empty">录入随机血糖后，这里会显示趋势。</div>
              <div class="chart-footnote">按测量记录顺序 · 最近最多 8 条</div>
            </div>
          </div>
          <div class="history-list-heading">
            <h3>全部历史记录</h3>
            <span>筛选后 {{ filteredRecords.length }} 条 / 总计 {{ records.length }} 条</span>
          </div>
          <div v-if="filteredRecords.length" class="history-record-list">
            <div v-for="record in filteredRecords" :key="record.id" class="history-record-card">
              <div class="history-type-icon" :class="{'fasting-icon': record.type === '空腹', 'postmeal-icon': record.type === '餐后'}">{{ record.type === '空腹' ? '晨' : record.type === '餐后' ? '餐' : record.type === '睡前' ? '夜' : '测' }}</div>
              <div class="history-record-main">
                <strong>{{ record.type }}血糖</strong>
                <span>{{ record.time }}</span>
              </div>
              <div class="history-record-number">{{ record.value }} <small>mmol/L</small></div>
            </div>
          </div>
          <div v-else class="chart-empty">还没有血糖记录，请先录入数据。</div>
        </div>
      </section>

      <section v-else-if="activeMenu === '健康分析'" class="content-section analysis-page">
        <div class="page-header">
          <div>
            <h2>健康分析</h2>
            <p>从记录数量、测量时段和数值变化了解患者血糖管理情况</p>
          </div>
          <div class="analysis-header-actions"><span class="analysis-demo-tag">演示数据分析</span><button class="report-print-button" @click="printHealthReport">打印 / 保存健康报告</button></div>
        </div>
        <div class="report-patient-strip"><strong>{{ patientName }}</strong><span>{{ patientId }}</span><span>{{ currentPatient.age }} 岁</span><span>{{ currentPatient.type }}</span><span>生成日期：{{ new Date().toLocaleDateString('zh-CN') }}</span></div>

        <div class="analysis-summary-grid">
          <div class="analysis-summary-card">
            <span>累计记录</span>
            <strong>{{ records.length }}</strong>
            <small>条血糖数据</small>
          </div>
          <div class="analysis-summary-card">
            <span>平均血糖</span>
            <strong>{{ averageValue }}</strong>
            <small>mmol/L</small>
          </div>
          <div class="analysis-summary-card">
            <span>最高记录值</span>
            <strong>{{ highestValue }}</strong>
            <small>mmol/L</small>
          </div>
          <div class="analysis-summary-card">
            <span>最低记录值</span>
            <strong>{{ lowestValue }}</strong>
            <small>mmol/L</small>
          </div>
        </div>

        <div class="analysis-two-column">
          <div class="panel analysis-panel">
            <div class="analysis-panel-heading">
              <div><h3>分时段平均血糖</h3><p>分别计算四种测量场景的平均值，不混合比较</p></div>
              <span>分类均值</span>
            </div>
            <div class="type-average-grid">
              <div v-for="item in typeStatistics" :key="item.type" class="type-average-card">
                <span>{{ item.type }}血糖</span>
                <strong>{{ item.average === '--' ? '--' : item.average }}</strong>
                <small>{{ item.average === '--' ? '暂无记录' : 'mmol/L' }}</small>
              </div>
            </div>
            <p class="type-average-note">各时段测量条件不同，平均值应在相同测量场景内观察；不要直接用单一数值判断是否达标。</p>
          </div>

          <div class="panel analysis-panel">
            <div class="analysis-panel-heading">
              <div><h3>数据概况</h3><p>当前已录入数据的基本情况</p></div>
              <span>记录质量</span>
            </div>
            <div class="analysis-insight-list">
              <div><span class="insight-mark teal-mark">✓</span><p>已记录 <strong>{{ records.length }}</strong> 次血糖测量。</p></div>
              <div><span class="insight-mark blue-mark">↗</span><p>覆盖 <strong>{{ typeStatistics.filter(item => item.count > 0).length }}</strong> 种测量时段。</p></div>
              <div><span class="insight-mark orange-mark">i</span><p>当前样本量较少，暂不适合判断长期控制趋势。</p></div>
            </div>
          </div>
        </div>

        <div class="analysis-two-column advanced-analysis-grid">
          <div class="panel analysis-panel">
            <div class="analysis-panel-heading"><div><h3>综合关注事项</h3><p>结合血糖记录、HbA1c 填写值和随访状态的规则提示</p></div><span class="ai-analysis-label">辅助评估</span></div>
            <ul class="risk-assessment-list"><li v-for="(item,index) in riskAssessment" :key="index">{{ item }}</li></ul>
          </div>
          <div class="panel analysis-panel">
            <div class="analysis-panel-heading"><div><h3>患者健康时间线</h3><p>最近的血糖和随访活动</p></div><span>最近 12 项</span></div>
            <div v-if="patientTimeline.length" class="patient-timeline"><div v-for="item in patientTimeline" :key="item.id" class="timeline-item"><span class="timeline-dot"></span><div><strong>{{ item.label }}</strong><small>{{ item.detail }} · {{ item.kind }}</small></div></div></div><div v-else class="chart-empty">暂无可展示的健康活动。</div>
          </div>
        </div>

        <div class="panel analysis-panel analysis-insight-panel">
          <div class="analysis-panel-heading">
            <div><h3>智能数据解读</h3><p>根据目前录入的测量类型、数值和记录分组生成的辅助摘要</p></div>
            <span class="ai-analysis-label">规则与趋势辅助</span>
          </div>
          <p class="analysis-summary-text">{{ analysisText }}</p><div class="trend-comparison-strip"><div><span>最近一组均值</span><strong>{{ trendSummary.recent }}</strong></div><div><span>前一组均值</span><strong>{{ trendSummary.previous }}</strong></div><div><span>差值</span><strong>{{ trendSummary.difference }}</strong></div><p>{{ trendSummary.text }}</p></div>
          <div class="analysis-caution">提示：以上内容仅为课程项目中的数据整理与辅助提示，不构成医学诊断。血糖目标范围需由医护人员结合个体情况设定。</div>
        </div>

        <div class="panel analysis-panel">
          <div class="analysis-panel-heading">
            <div><h3>后续管理建议</h3><p>帮助完善血糖数据记录</p></div>
            <span>管理参考</span>
          </div>
          <div class="management-tip-grid">
            <div><b>01</b><strong>规律测量</strong><p>按照医护人员制定的计划，在相对固定的时段记录血糖。</p></div>
            <div><b>02</b><strong>补充测量场景</strong><p>记录空腹、餐后或睡前等时段，便于对比不同场景。</p></div>
            <div><b>03</b><strong>结合生活记录</strong><p>可在随访时补充饮食、运动及用药情况，帮助医生综合评估。</p></div>
          </div>
        </div>
      </section>

    <section v-else-if="activeMenu === '随访管理'" class="content-section">
      <div class="page-header">
        <div><h2>随访管理</h2><p>创建随访计划、跟踪处理状态并记录管理事项</p></div>
        <span class="analysis-demo-tag">演示患者 · 本地保存</span>
      </div>

      <div class="followup-summary-grid">
        <div class="analysis-summary-card"><span>全部计划</span><strong>{{ followups.length }}</strong><small>条随访任务</small></div>
        <div class="analysis-summary-card"><span>待处理</span><strong>{{ pendingFollowups.length }}</strong><small>待随访或进行中</small></div>
        <div class="analysis-summary-card"><span>已完成</span><strong>{{ followups.filter(item => item.status === '已完成').length }}</strong><small>已完成任务</small></div>
        <div class="analysis-summary-card"><span>逾期任务</span><strong>{{ overdueFollowups }}</strong><small>请及时核对日期</small></div>
      </div>

      <div class="panel followup-create-panel">
        <h3>新增随访计划</h3>
        <div class="followup-form-grid">
          <label>随访事项<input v-model="followupTitle" placeholder="例如：月度血糖情况回访" /></label>
          <label>计划日期<input v-model="followupDate" type="date" /></label>
          <label class="followup-note-field">备注<textarea v-model="followupNote" rows="2" placeholder="记录本次随访重点（选填）"></textarea></label>
        </div>
        <button class="add-button" @click="addFollowup">添加随访计划</button>
        <p class="message">{{ followupMessage }}</p>
      </div>

      <div class="panel care-plan-panel">
        <div class="panel-heading"><div><h3>个性化健康管理计划</h3><p>为 {{ patientName }} 建立监测、饮食、运动或复查计划</p></div><span class="analysis-demo-tag">当前患者独立计划</span></div>
        <div class="care-plan-create-grid">
          <label>计划名称<input v-model="carePlanTitle" placeholder="例如：每周复核血糖记录" /></label>
          <label>计划类别<select v-model="carePlanCategory"><option>监测</option><option>饮食</option><option>运动</option><option>复查</option><option>健康教育</option></select></label>
          <label>执行频率<input v-model="carePlanFrequency" placeholder="例如：每周 3 次" /></label>
          <label>计划备注<input v-model="carePlanNote" placeholder="补充执行说明（选填）" /></label>
        </div>
        <button class="add-button" @click="addCarePlan">新增管理计划</button><p class="message">{{ carePlanMessage }}</p>
        <div v-if="currentPatient.carePlans && currentPatient.carePlans.length" class="care-plan-list"><div v-for="plan in currentPatient.carePlans" :key="plan.id" class="care-plan-item"><div><strong>{{ plan.title }}</strong><span>{{ plan.category }} · {{ plan.frequency }}</span><small>{{ plan.note || '暂无备注' }}</small></div><button class="followup-action-button" @click="toggleCarePlan(plan)">{{ plan.status === '已完成' ? '重新开启' : '标记完成' }}</button><span class="followup-status" :class="plan.status === '已完成' ? 'done' : 'pending'">{{ plan.status }}</span></div></div><div v-else class="empty-state">还没有管理计划，可以从上方创建。</div>
      </div>

      <div class="panel">
        <div class="panel-heading"><div><h3>随访任务列表</h3><p>可将任务标记为已完成，也可以重新设为待随访</p></div><span class="section-note">共 {{ followups.length }} 项</span></div>
        <div v-if="followups.length" class="followup-list">
          <div v-for="item in followups" :key="item.id" class="followup-task-card">
            <div class="followup-task-main">
              <div class="followup-task-title-row"><strong>{{ item.title }}</strong><span class="followup-status" :class="item.status === '已完成' ? 'done' : item.date < new Date().toISOString().slice(0, 10) ? 'overdue' : 'pending'">{{ item.status === '已完成' ? '已完成' : item.date < new Date().toISOString().slice(0, 10) ? '已逾期' : item.status }}</span></div>
              <p>{{ item.note }}</p><small>计划日期：{{ item.date }}</small>
              <div class="followup-feedback-grid"><label>随访结果<input v-model="item.outcome" placeholder="例如：已完成沟通" /></label><label>患者反馈 / 医生备注<input v-model="item.feedback" placeholder="记录本次随访情况" /></label><button class="text-button" @click="saveFollowupOutcome(item)">保存记录</button></div>
            </div>
            <button class="followup-action-button" @click="completeFollowup(item)">{{ item.status === '已完成' ? '重新开启' : '标记完成' }}</button>
          </div>
        </div>
        <div v-else class="empty-state"><strong>暂时没有随访计划</strong><p>可以在上方添加第一条计划。</p></div>
      </div>
      <div class="analysis-caution">本页面为课程项目演示。实际临床随访安排应由医护人员制定；逾期提示仅依据计划日期计算。</div>
      <div class="panel activity-log-panel"><div class="panel-heading"><div><h3>患者管理操作记录</h3><p>记录当前患者近期的重要管理操作</p></div><span class="section-note">最近 20 项</span></div><div v-if="currentPatient.activityLog && currentPatient.activityLog.length" class="activity-log-list"><div v-for="log in currentPatient.activityLog.slice(0,20)" :key="log.id" class="activity-log-item"><span class="timeline-dot"></span><div><strong>{{ log.title }}</strong><small>{{ log.detail }} · {{ new Date(log.date).toLocaleString('zh-CN') }}</small></div></div></div><div v-else class="empty-state">当前患者还没有操作记录。</div></div>
    </section>

    <section v-else-if="activeMenu === '数据中心'" class="content-section">
      <div class="page-header"><div><h2>数据中心</h2><p>管理当前患者的血糖数据交换、备份导出与标准化数据导入</p></div><span class="analysis-demo-tag">本地演示数据</span></div>
      <div class="analysis-summary-grid"><div class="analysis-summary-card"><span>当前患者</span><strong class="data-kpi-text">{{ patientName }}</strong><small>{{ patientId }}</small></div><div class="analysis-summary-card"><span>血糖记录</span><strong>{{ records.length }}</strong><small>条记录</small></div><div class="analysis-summary-card"><span>随访任务</span><strong>{{ followups.length }}</strong><small>条任务</small></div><div class="analysis-summary-card"><span>管理计划</span><strong>{{ currentPatient.carePlans.length }}</strong><small>项计划</small></div></div>
      <div class="data-center-grid">
        <div class="panel"><div class="data-center-icon">CSV</div><h3>血糖记录 CSV 交换</h3><p>导出当前患者的血糖记录，或导入本系统导出的 CSV 模板。导入时会检查数值并跳过明显重复记录。</p><button class="add-button" @click="exportGlucoseCsv">导出血糖 CSV</button><label class="file-import-label">选择 CSV 文件导入<input type="file" accept=".csv,text/csv" @change="importGlucoseCsv" /></label></div>
        <div class="panel"><div class="data-center-icon">FHIR</div><h3>FHIR R4 Bundle</h3><p>可导出当前患者的 FHIR R4 演示 Bundle；也可解析 Bundle 中的血糖 Observation，导入为当前患者的血糖记录。</p><button class="add-button" @click="exportFhirBundle">导出 FHIR R4 Bundle</button><label class="file-import-label">选择 FHIR JSON 文件导入<input type="file" accept=".json,application/fhir+json,application/json" @change="importFhirJson" /></label></div>
        <div class="panel"><div class="data-center-icon">BACKUP</div><h3>完整数据备份与恢复</h3><p>将所有患者档案、血糖记录、随访任务和管理计划打包保存。恢复前会检查文件结构并要求二次确认。</p><button class="add-button" @click="exportFullBackup">导出完整备份</button><label class="file-import-label">选择备份文件恢复<input type="file" accept=".json,application/json" @change="importFullBackup" /></label></div>
      </div>
      <div class="panel import-status-panel"><div class="panel-heading"><div><h3>数据交换状态</h3><p>导入和导出操作反馈</p></div><span class="section-note">{{ importBusy ? '处理中' : '等待操作' }}</span></div><p class="message">{{ importMessage || '尚未执行数据交换操作。' }}</p><div class="analysis-caution">说明：当前仅在浏览器本地解析文件，不连接医院 FHIR 服务器。FHIR 导入目前只提取可识别的血糖 Observation，不会自动覆盖患者身份信息、药物或临床计划。导入前请确认文件属于当前选中的演示患者。</div></div>
      <div class="panel"><div class="panel-heading"><div><h3>数据完整性检查</h3><p>当前患者数据的基础质量提示</p></div></div><ul class="risk-assessment-list"><li>患者档案：{{ patientName }}（{{ patientId }}），{{ currentPatient.age }} 岁；请核对基本信息是否完整。</li><li>血糖记录：{{ records.length }} 条；系统仅接受大于 0 且不超过 50 mmol/L 的导入数值。</li><li>随访管理：{{ pendingFollowups.length }} 项尚未完成，{{ overdueFollowups }} 项已逾期。</li><li>健康资料：HbA1c {{ patientProfile.hba1c || '尚未填写' }}；未填写的化验指标不会被系统自动推算。</li></ul></div>
    </section>
    </main>
  </div>
</template>


<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Noto+Sans+SC:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'DM Sans', 'Noto Sans SC', sans-serif;
  color: #243447;
  background: #f5f7fb;
  font-synthesis: none;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #f5f7fb;
  color: #243447;
}

button, input, select, textarea {
  font: inherit;
}

.app-layout {
  display: flex;
  min-height: 100vh;
  background: #f5f7fb;
}

.sidebar {
  width: 248px;
  min-height: 100vh;
  padding: 30px 18px;
  background: #172b43;
  color: #fff;
  flex-shrink: 0;
}

.logo {
  font-size: 22px;
  font-weight: 800;
  letter-spacing: -0.7px;
  padding: 0 12px;
}

.logo-subtitle {
  color: #91a6bd;
  font-size: 11px;
  letter-spacing: 1.5px;
  padding: 8px 12px 38px;
}

.menu-item {
  display: flex;
  align-items: center;
  width: 100%;
  padding: 13px 15px;
  margin-bottom: 7px;
  border: 0;
  border-radius: 10px;
  background: transparent;
  color: #b9c8d8;
  text-align: left;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all .2s ease;
}

.menu-item:hover {
  background: #243d59;
  color: white;
}

.menu-item.active {
  background: #315d78;
  color: white;
  box-shadow: inset 3px 0 #64d6c1;
}

.main-content {
  flex: 1;
  min-width: 0;
  padding: 34px 42px;
}
.topbar {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  margin-bottom: 30px;
  width: 100%;
}

.topbar > div:first-child {
  grid-column: 2;
  text-align: center;
}

.topbar h1 {
  margin: 0 0 10px;
  color: #173b55;
  font-size: 34px;
  font-weight: 800;
  letter-spacing: 2px;
}

.topbar p {
  margin: 0;
  color: #71869a;
  font-size: 15px;
  letter-spacing: 1px;
}

.topbar .user-tag {
  grid-column: 3;
  justify-self: end;
}

.user-info {
  color: #738398;
  font-size: 13px;
}

.welcome-card {
  padding: 32px;
  margin-bottom: 25px;
  border: 1px solid #e4edf2;
  border-radius: 17px;
  background: linear-gradient(120deg, #e8f4f5, #edf3fc);
}

.welcome-card h2 {
  margin-top: 0;
  color: #1d4056;
  font-size: 23px;
  font-weight: 700;
}

.welcome-card p {
  color: #687f91;
  line-height: 1.8;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px;
  margin-bottom: 25px;
}

.stat-card,
.panel {
  padding: 23px;
  border: 1px solid #e9eef4;
  border-radius: 15px;
  background: #fff;
  box-shadow: 0 4px 18px rgba(36, 57, 79, .035);
}

.stat-card span {
  display: block;
  margin-bottom: 13px;
  color: #8290a1;
  font-size: 13px;
}

.stat-card strong {
  color: #245c72;
  font-size: 30px;
  font-weight: 700;
  letter-spacing: -1px;
}

.stat-card small {
  margin-left: 7px;
  color: #8290a1;
  font-size: 12px;
}

.content-section {
  margin-top: 12px;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 25px;
}

.page-header h2 {
  margin: 0 0 8px;
  color: #20364c;
  font-size: 24px;
  font-weight: 700;
}

.page-header p {
  margin: 0;
  color: #8492a3;
  font-size: 13px;
}
.panel {
  margin-bottom: 22px;
}

.panel h3 {
  margin-top: 0;
  margin-bottom: 18px;
  color: #263e53;
  font-size: 17px;
  font-weight: 700;
}

input,
select,
textarea {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid #e0e7ef;
  border-radius: 9px;
  margin-top: 7px;
  margin-bottom: 16px;
  background: #fbfcfe;
  color: #34495e;
  font-size: 14px;
  outline: none;
  transition: border .2s, box-shadow .2s;
}

input:focus,
select:focus,
textarea:focus {
  border-color: #68b8b0;
  box-shadow: 0 0 0 3px rgba(104, 184, 176, .13);
  background: white;
}

button {
  cursor: pointer;
  font-family: inherit;
}

.primary-button {
  padding: 12px 22px;
  border: 0;
  border-radius: 9px;
  background: #287d82;
  color: white;
  font-size: 14px;
  font-weight: 600;
  box-shadow: 0 4px 10px rgba(40, 125, 130, .15);
  transition: all .2s ease;
}

.primary-button:hover {
  background: #206a70;
  transform: translateY(-1px);
  box-shadow: 0 6px 14px rgba(40, 125, 130, .2);
}

.record-item,
.follow-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 17px 0;
  border-bottom: 1px solid #edf1f5;
}

.record-item:last-child,
.follow-item:last-child {
  border-bottom: none;
}

.status {
  display: inline-block;
  padding: 6px 12px;
  border-radius: 20px;
  background: #e7f5f0;
  color: #36816c;
  font-size: 12px;
  font-weight: 600;
  white-space: nowrap;
}

.patient-info {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 15px;
}

.patient-info div {
  padding: 17px;
  border: 1px solid #edf1f5;
  border-radius: 11px;
  background: #f8fafc;
}

.patient-info span {
  display: block;
  margin-bottom: 8px;
  color: #8492a3;
  font-size: 12px;
}

.patient-info strong {
  color: #344b60;
  font-size: 15px;
}

@media (max-width: 900px) {
  .sidebar {
    width: 205px;
  }

  .main-content {
    padding: 25px;
  }
}

@media (max-width: 768px) {
  .app-layout {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
    min-height: auto;
    padding: 20px;
  }

  .logo-subtitle {
    padding-bottom: 18px;
  }

  .main-content {
    padding: 18px;
  }

  .stats-grid,
  .patient-info {
    grid-template-columns: 1fr;
  }

  .topbar {
    gap: 12px;
    flex-wrap: wrap;
  }
}
/* ===== 智护云医首页全新布局 ===== */

.dashboard {
  max-width: 1450px;
  margin: 0 auto;
}

.dashboard-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  margin-bottom: 25px;
}

.eyebrow {
  color: #438b8b;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 2px;
  margin-bottom: 10px;
}

.dashboard-heading h2 {
  margin: 0;
  color: #1d3045;
  font-size: 27px;
  font-weight: 750;
  letter-spacing: -1px;
}

.dashboard-heading p {
  color: #8794a4;
  font-size: 13px;
  margin: 9px 0 0;
}

.dashboard-date {
  color: #718394;
  background: white;
  border: 1px solid #e8edf2;
  border-radius: 30px;
  padding: 10px 15px;
  font-size: 12px;
  white-space: nowrap;
}

.online-dot {
  display: inline-block;
  width: 7px;
  height: 7px;
  margin-right: 7px;
  border-radius: 50%;
  background: #46ae91;
}

.dashboard-banner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 175px;
  padding: 30px 36px;
  margin-bottom: 30px;
  overflow: hidden;
  border-radius: 17px;
  background: linear-gradient(115deg, #173d50, #285e6c);
  color: white;
  position: relative;
}

.banner-tag {
  color: #a9d8d1;
  font-size: 10px;
  letter-spacing: 2px;
  font-weight: 700;
}

.dashboard-banner h3 {
  margin: 15px 0 9px;
  font-size: 23px;
  letter-spacing: -.5px;
}

.dashboard-banner p {
  color: #c4d9dc;
  font-size: 13px;
  margin: 0;
}

.banner-symbol {
  width: 100px;
  height: 100px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(255,255,255,.2);
  border-radius: 28px;
  background: rgba(255,255,255,.08);
  color: #b7e6dc;
  font-size: 55px;
  transform: rotate(8deg);
}

.section-heading {
  display: flex;
  align-items: end;
  justify-content: space-between;
  margin-bottom: 16px;
}

.section-heading h3,
.panel-heading h3 {
  margin: 0;
  color: #273b50;
  font-size: 17px;
}

.section-heading p,
.panel-heading p {
  color: #97a2af;
  font-size: 12px;
  margin: 6px 0 0;
}

.section-note {
  color: #8a9ba8;
  font-size: 11px;
}

.dashboard-stats {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 15px;
  margin-bottom: 25px;
}

.metric-card {
  min-width: 0;
  padding: 20px;
  border: 1px solid #e9eef2;
  border-radius: 13px;
  background: white;
  box-shadow: 0 3px 14px rgba(34,54,73,.025);
  transition: transform .2s ease, box-shadow .2s ease;
}

.metric-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 22px rgba(34,54,73,.07);
}

.metric-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #81909e;
  font-size: 12px;
}

.metric-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 10px;
  font-size: 18px;
}

.metric-icon.blue {
  background: #eaf1fc;
  color: #5483c1;
}

.metric-icon.teal {
  background: #e6f5f1;
  color: #399887;
}

.metric-icon.purple {
  background: #f0ecfa;
  color: #8c77bd;
}

.metric-icon.orange {
  background: #fff2e8;
  color: #d38d58;
}

.metric-number {
  margin-top: 15px;
  color: #233c50;
  font-size: 29px;
  font-weight: 750;
  letter-spacing: -1px;
}

.metric-number small {
  font-size: 11px;
  font-weight: 500;
  color: #8796a4;
  letter-spacing: 0;
}

.metric-bottom {
  margin-top: 8px;
  color: #a0aab5;
  font-size: 11px;
}
.dashboard-columns {
  display: grid;
  grid-template-columns: 1.35fr 1fr;
  gap: 18px;
  margin-bottom: 20px;
}

.dashboard-panel {
  min-width: 0;
  padding: 23px;
  border: 1px solid #e9eef2;
  border-radius: 14px;
  background: white;
  box-shadow: 0 3px 14px rgba(34,54,73,.025);
}

.panel-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 20px;
}

.text-button {
  border: none;
  background: transparent;
  color: #438b8b;
  font-size: 12px;
  cursor: pointer;
}

.text-button:hover {
  color: #245e65;
}

.empty-state {
  min-height: 190px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.empty-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 45px;
  height: 45px;
  border-radius: 13px;
  background: #edf5f4;
  color: #559b91;
  font-size: 23px;
  margin-bottom: 12px;
}

.empty-state strong {
  color: #405366;
  font-size: 13px;
}

.empty-state p {
  color: #9aa6b1;
  font-size: 11px;
  margin: 7px 0 13px;
}

.dashboard-button {
  border: none;
  border-radius: 7px;
  padding: 10px 15px;
  background: #397f80;
  color: white;
  font-size: 12px;
  cursor: pointer;
  transition: background .2s;
}

.dashboard-button:hover {
  background: #286769;
}

.dashboard-record {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 13px 0;
  border-bottom: 1px solid #f0f2f4;
}

.dashboard-record:last-child {
  border-bottom: none;
}

.record-indicator {
  width: 8px;
  height: 8px;
  flex-shrink: 0;
  border-radius: 50%;
  background: #58a69a;
}

.record-description {
  display: flex;
  flex: 1;
  min-width: 0;
  flex-direction: column;
  gap: 5px;
}

.record-description strong {
  color: #43566a;
  font-size: 12px;
}

.record-description span {
  color: #9ba6b1;
  font-size: 10px;
}

.dashboard-record-value {
  color: #2c6570;
  font-size: 17px;
  font-weight: 700;
  white-space: nowrap;
}

.dashboard-record-value small {
  color: #9aa6b1;
  font-size: 10px;
  font-weight: 400;
}
.patient-badge {
  padding: 6px 10px;
  border-radius: 20px;
  background: #edf5f3;
  color: #4b9182;
  font-size: 10px;
  white-space: nowrap;
}

.patient-profile {
  display: flex;
  align-items: center;
  gap: 13px;
  padding: 12px 0 20px;
  border-bottom: 1px solid #eff2f4;
}

.patient-avatar {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  flex-shrink: 0;
  border-radius: 14px;
  background: #e9f1f5;
  color: #477b8a;
  font-size: 20px;
  font-weight: 700;
}

.patient-profile h4 {
  margin: 0 0 6px;
  color: #344b5d;
  font-size: 15px;
}

.patient-profile span {
  color: #9aa6b1;
  font-size: 11px;
}

.patient-details {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  padding: 18px 0;
}

.patient-details div {
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.patient-details span {
  color: #9aa6b1;
  font-size: 11px;
}

.patient-details strong {
  color: #43586a;
  font-size: 12px;
}

.full-button {
  width: 100%;
}

.ai-dashboard-panel {
  display: flex;
  align-items: flex-start;
  gap: 16px;
  padding: 22px 24px;
  border: 1px solid #e3eeec;
  border-radius: 14px;
  background: #f5faf9;
}

.ai-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  flex-shrink: 0;
  border-radius: 12px;
  background: #e1f0ec;
  color: #438f82;
  font-size: 23px;
}

.ai-content {
  flex: 1;
  min-width: 0;
}

.ai-title {
  display: flex;
  align-items: center;
  gap: 12px;
}

.ai-title h3 {
  margin: 0;
  color: #355a59;
  font-size: 15px;
}

.ai-title span {
  color: #82a9a1;
  font-size: 9px;
  letter-spacing: 1px;
}

.ai-content p {
  margin: 10px 0 8px;
  color: #718a87;
  font-size: 12px;
  line-height: 1.8;
}

.ai-content small {
  color: #9aaba7;
  font-size: 10px;
}

@media (max-width: 900px) {
  .dashboard-stats {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .dashboard-columns {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .dashboard-heading {
    align-items: flex-start;
    flex-direction: column;
  }

  .dashboard-date {
    display: none;
  }

  .dashboard-banner {
    padding: 23px;
  }

  .dashboard-banner h3 {
    font-size: 19px;
  }

  .banner-symbol {
    width: 60px;
    height: 60px;
    font-size: 32px;
  }

  .section-note {
    display: none;
  }

  .dashboard-stats {
    gap: 10px;
  }

  .metric-card {
    padding: 14px;
  }

  .metric-number {
    font-size: 24px;
  }

  .dashboard-panel {
    padding: 17px;
  }

  .ai-dashboard-panel {
    padding: 17px;
  }
}
/* ===== 横向顶部导航栏 ===== */

.app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  width: 100%;
}

.top-navigation {
  width: 100%;
  min-height: 94px;
  box-sizing: border-box;
  padding: 0 5%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 30px;
  background: #172b43;
  color: #ffffff;
  flex-shrink: 0;
  box-shadow: 0 4px 18px rgba(20, 40, 60, .12);
}

.top-brand {
  display: flex;
  align-items: center;
  gap: 13px;
  flex-shrink: 0;
}

.top-brand-icon {
  width: 48px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 14px;
  background: #397f80;
  color: white;
  font-size: 25px;
  font-weight: 800;
}

.top-brand h2 {
  margin: 0;
  color: white;
  font-size: 23px;
  font-weight: 800;
  letter-spacing: 1px;
}

.top-brand p {
  margin: 5px 0 0;
  color: #a9c5cf;
  font-size: 11px;
  letter-spacing: 1px;
}

.top-menu {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  flex: 1;
}

.top-menu-button {
  padding: 13px 17px;
  border: none;
  border-radius: 9px;
  background: transparent;
  color: #bdcbd8;
  font-size: 14px;
  font-weight: 600;
  white-space: nowrap;
  cursor: pointer;
  transition: all .2s ease;
}

.top-menu-button:hover {
  background: #263f59;
  color: white;
}

.top-menu-button.active {
  background: #397f80;
  color: white;
}
.top-demo {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
  padding: 10px 14px;
  border: 1px solid rgba(255, 255, 255, .13);
  border-radius: 24px;
  color: #c5d5df;
  font-size: 12px;
  white-space: nowrap;
}

.top-demo-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #72d5bd;
}

@media (max-width: 900px) {
  .top-navigation {
    flex-wrap: wrap;
    gap: 14px;
    padding: 16px 22px;
  }

  .top-menu {
    order: 3;
    flex-basis: 100%;
    justify-content: flex-start;
    flex-wrap: wrap;
  }

  .top-menu-button {
    padding: 10px 12px;
  }
}

/* ===== 糖尿病健康主题横幅 ===== */

.health-banner {
  width: 100%;
  min-height: 260px;
  box-sizing: border-box;
  padding: 38px 48px;
  margin-bottom: 30px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 30px;
  overflow: hidden;
  border-radius: 18px;
  background: linear-gradient(120deg, #173b55, #176b70);
  color: #ffffff;
  position: relative;
}

.banner-content {
  position: relative;
  z-index: 1;
  max-width: 620px;
}

.banner-tag {
  display: inline-block;
  padding: 7px 12px;
  border: 1px solid rgba(255,255,255,.25);
  border-radius: 20px;
  color: #a9e8df;
  font-size: 11px;
  letter-spacing: 2px;
  margin-bottom: 16px;
}

.banner-content h1 {
  margin: 0 0 14px;
  color: #ffffff;
  font-size: 34px;
  font-weight: 800;
}

.banner-content p {
  margin: 0;
  color: #d0e6e8;
  font-size: 14px;
  line-height: 1.9;
}

.banner-bottom {
  display: flex;
  gap: 12px;
  margin-top: 24px;
}

.banner-bottom span {
  padding: 8px 13px;
  border-radius: 20px;
  background: rgba(255,255,255,.12);
  color: #ffffff;
  font-size: 12px;
}


/* ===== 本轮界面优化：标题、欢迎区与患者档案 ===== */
.topbar {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 28px;
  text-align: center;
}

.topbar > div:first-child {
  text-align: center;
}

.topbar h1 {
  margin: 0 0 8px;
  color: #173b55;
  font-size: 30px;
  font-weight: 800;
  letter-spacing: 1px;
}

.topbar p {
  margin: 0;
  color: #71869a;
  font-size: 13px;
  letter-spacing: .5px;
}

.dashboard-heading {
  justify-content: center;
  text-align: center;
  margin: 4px 0 30px;
}

.dashboard-welcome {
  width: 100%;
  padding: 8px 20px 4px;
  text-align: center;
}

.dashboard-welcome .eyebrow {
  margin-bottom: 12px;
}

.dashboard-heading h2 {
  font-size: 30px;
  letter-spacing: 0;
}

.dashboard-heading p {
  margin-top: 11px;
  font-size: 14px;
  line-height: 1.8;
}

.patient-record-hero {
  display: flex;
  align-items: center;
  gap: 18px;
  margin: 4px 0 28px;
  padding: 24px;
  border: 1px solid #e5edf2;
  border-radius: 16px;
  background: linear-gradient(115deg, #f3f8fb 0%, #f1f8f6 100%);
}

.patient-record-avatar {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 62px;
  height: 62px;
  flex: 0 0 62px;
  border-radius: 18px;
  background: #dcefeb;
  color: #28766f;
  font-size: 25px;
  font-weight: 800;
}

.patient-record-identity {
  min-width: 0;
}

.patient-record-kicker {
  color: #438b8b;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 1.8px;
}

.patient-record-identity h2 {
  margin: 5px 0 4px;
  color: #20384d;
  font-size: 23px;
  font-weight: 800;
}

.patient-record-identity p {
  margin: 0;
  color: #7b8b9b;
  font-size: 12px;
}

.patient-record-status {
  margin-left: auto;
  padding: 8px 13px;
  border-radius: 20px;
  background: #e1f3ed;
  color: #287a63;
  font-size: 12px;
  font-weight: 700;
  white-space: nowrap;
}

.patient-record-section-title {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  margin: 0 2px 14px;
}

.patient-record-section-title h4 {
  margin: 0;
  color: #263e53;
  font-size: 16px;
  font-weight: 800;
}

.patient-record-section-title span {
  color: #93a0ad;
  font-size: 12px;
}

.patient-info {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 13px;
}

.patient-info-item {
  min-width: 0;
  padding: 18px 19px;
  border: 1px solid #e8eef3;
  border-radius: 12px;
  background: #fbfcfd;
}

.patient-info-item span {
  display: block;
  margin-bottom: 9px;
  color: #8795a4;
  font-size: 12px;
}

.patient-info-item strong {
  display: block;
  color: #30485d;
  font-size: 15px;
  font-weight: 700;
  overflow-wrap: anywhere;
}

@media (max-width: 600px) {
  .patient-record-hero {
    align-items: flex-start;
    flex-wrap: wrap;
    padding: 18px;
  }

  .patient-record-status {
    margin-left: 0;
  }

  .patient-info {
    grid-template-columns: 1fr;
  }

  .dashboard-heading h2 {
    font-size: 25px;
  }
}


/* ===== 第二轮优化：血糖趋势图与健康分析 ===== */
.glucose-history-panel { padding: 25px; }
.chart-panel-heading, .analysis-panel-heading, .history-list-heading {
  display: flex; align-items: center; justify-content: space-between; gap: 14px;
}
.chart-panel-heading { margin-bottom: 20px; }
.chart-panel-heading h3, .history-list-heading h3 { margin: 0 0 6px; color: #263e53; font-size: 18px; }
.chart-panel-heading p { margin: 0; color: #8998a6; font-size: 12px; }
.chart-unit { padding: 7px 11px; border-radius: 8px; background: #eef6f5; color: #438b83; font-size: 11px; font-weight: 700; }
.glucose-chart-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
.glucose-chart-card { min-width: 0; padding: 17px; border: 1px solid #e8eef2; border-radius: 14px; background: #fbfcfd; }
.glucose-chart-title { display: flex; align-items: center; gap: 9px; }
.glucose-chart-title strong { color: #344b5e; font-size: 14px; }
.glucose-chart-title small { margin-left: auto; color: #99a5af; font-size: 11px; }
.chart-dot { width: 9px; height: 9px; border-radius: 50%; }
.fasting-dot, .fasting-point { background: #329b8e; fill: #329b8e; }
.postmeal-dot, .postmeal-point { background: #e1a15a; fill: #e1a15a; }
.sleep-dot, .sleep-point { background: #7d91c7; fill: #7d91c7; }
.random-dot, .random-point { background: #a28ac5; fill: #a28ac5; }
.chart-wrap { width: 100%; margin-top: 10px; }
.chart-wrap svg { display: block; width: 100%; height: auto; overflow: visible; }
.chart-grid-line { stroke: #e8edf0; stroke-width: 1; stroke-dasharray: 4 5; }
.fasting-line, .postmeal-line, .sleep-line, .random-line { fill: none; stroke-width: 3; stroke-linecap: round; stroke-linejoin: round; }
.fasting-line { stroke: #329b8e; }
.postmeal-line { stroke: #e1a15a; }
.sleep-line { stroke: #7d91c7; }
.random-line { stroke: #a28ac5; }
.fasting-point, .postmeal-point, .sleep-point, .random-point { stroke: #fff; stroke-width: 3; }
.chart-value-label { fill: #657989; font-size: 12px; font-weight: 700; }
.chart-empty { min-height: 155px; display: flex; align-items: center; justify-content: center; color: #9aa7b1; font-size: 12px; text-align: center; }
.chart-footnote { color: #a0abb4; font-size: 10px; text-align: right; }
.history-list-heading { margin: 28px 0 13px; }
.history-list-heading h3 { margin: 0; font-size: 16px; }
.history-list-heading span { color: #94a1ac; font-size: 11px; }
.history-record-list { display: grid; gap: 9px; }
.history-record-card { display: flex; align-items: center; gap: 13px; padding: 13px 15px; border: 1px solid #edf0f3; border-radius: 11px; background: #fff; }
.history-type-icon { width: 36px; height: 36px; display: flex; align-items: center; justify-content: center; border-radius: 11px; background: #f0f3f6; color: #64798a; font-weight: 800; }
.history-type-icon.fasting-icon { background: #e8f5f1; color: #328b7e; }
.history-type-icon.postmeal-icon { background: #fff3e7; color: #c88945; }
.history-record-main { display: flex; flex-direction: column; gap: 4px; }
.history-record-main strong { color: #354c60; font-size: 13px; }
.history-record-main span { color: #9aa6b0; font-size: 11px; }
.history-record-number { margin-left: auto; color: #2c5665; font-size: 17px; font-weight: 800; }
.history-record-number small { color: #98a5ae; font-size: 10px; font-weight: 500; }
.analysis-demo-tag { padding: 7px 11px; border-radius: 20px; background: #edf5f4; color: #4b8b82; font-size: 11px; white-space: nowrap; }
.analysis-summary-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; margin-bottom: 18px; }
.analysis-summary-card { padding: 19px; border: 1px solid #e8eef2; border-radius: 13px; background: #fff; box-shadow: 0 3px 14px rgba(34,54,73,.025); }
.analysis-summary-card span { display: block; color: #8493a0; font-size: 12px; }
.analysis-summary-card strong { display: block; margin: 10px 0 5px; color: #285c6b; font-size: 27px; }
.analysis-summary-card small { color: #a0abb4; font-size: 10px; }
.analysis-two-column { display: grid; grid-template-columns: 1.15fr 1fr; gap: 16px; }
.analysis-panel { padding: 22px; }
.analysis-panel-heading { margin-bottom: 18px; }
.analysis-panel-heading h3 { margin: 0 0 5px; color: #2d4558; font-size: 16px; }
.analysis-panel-heading p { margin: 0; color: #96a2ac; font-size: 11px; }
.analysis-panel-heading > span { color: #78a19a; font-size: 10px; white-space: nowrap; }
.type-average-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; }
.type-average-card { padding: 15px 12px; border: 1px solid #edf0f2; border-radius: 11px; background: #fbfcfd; }
.type-average-card span, .type-average-card small { display: block; color: #8796a2; font-size: 11px; }
.type-average-card strong { display: block; margin: 10px 0 4px; color: #2d6570; font-size: 23px; }
.type-average-note { margin: 14px 0 0; color: #929fa8; font-size: 11px; line-height: 1.7; }
.type-stat-list { display: grid; gap: 17px; }
.type-stat-row { display: grid; grid-template-columns: 75px minmax(50px, 1fr) 43px 76px; align-items: center; gap: 9px; }
.type-stat-name { color: #526879; font-size: 12px; }
.type-stat-track { height: 7px; overflow: hidden; border-radius: 8px; background: #edf1f3; }
.type-stat-track span { display: block; height: 100%; border-radius: inherit; background: linear-gradient(90deg, #75bdb0, #398f87); }
.type-stat-row > strong { color: #516979; font-size: 11px; text-align: right; }
.type-stat-row > small { color: #9aa6b0; font-size: 10px; text-align: right; }
.analysis-insight-list { display: grid; gap: 14px; }
.analysis-insight-list > div { display: flex; align-items: center; gap: 10px; }
.analysis-insight-list p { margin: 0; color: #718493; font-size: 12px; line-height: 1.7; }
.analysis-insight-list strong { color: #315c6b; }
.insight-mark { width: 27px; height: 27px; display: flex; align-items: center; justify-content: center; flex: 0 0 27px; border-radius: 9px; font-size: 13px; font-weight: 800; }
.teal-mark { background: #e8f5f1; color: #3b9385; }
.blue-mark { background: #edf2fa; color: #6387b5; }
.orange-mark { background: #fff3e8; color: #cb9055; }
.analysis-insight-panel { margin-top: 16px; }
.ai-analysis-label { padding: 6px 10px; border-radius: 7px; background: #eef5f4; }
.analysis-summary-text { margin: 0; padding: 16px 18px; border-radius: 11px; background: #f7faf9; color: #58716f; font-size: 13px; line-height: 1.9; }
.analysis-caution { margin-top: 13px; color: #9a8c76; font-size: 10px; line-height: 1.7; }
.management-tip-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 13px; }
.management-tip-grid > div { padding: 16px; border: 1px solid #edf0f2; border-radius: 11px; background: #fcfdfd; }
.management-tip-grid b { display: block; margin-bottom: 12px; color: #7eb1a7; font-size: 11px; letter-spacing: 1px; }
.management-tip-grid strong { color: #3b5365; font-size: 13px; }
.management-tip-grid p { margin: 8px 0 0; color: #8a99a5; font-size: 11px; line-height: 1.8; }
@media (max-width: 900px) {
  .glucose-chart-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .analysis-two-column { grid-template-columns: 1fr; }
  .type-average-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .analysis-summary-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 600px) {
  .glucose-history-panel, .analysis-panel { padding: 16px; }
  .analysis-summary-grid { gap: 9px; }
  .analysis-summary-card { padding: 14px; }
  .analysis-summary-card strong { font-size: 23px; }
  .type-stat-row { grid-template-columns: 65px minmax(35px, 1fr) 36px; }
  .type-stat-row > small { grid-column: 2 / 4; text-align: left; }
  .management-tip-grid { grid-template-columns: 1fr; }
  .glucose-chart-grid { grid-template-columns: 1fr; }
  .chart-panel-heading { align-items: flex-start; }
}



/* 第四轮：工作台提醒、健康档案编辑与随访任务 */
.daily-task-panel { margin: 22px 0; padding: 22px; }
.daily-task-grid { display:grid; grid-template-columns:repeat(3,minmax(0,1fr)); gap:14px; }
.daily-task-grid > div { background:#f6f9fc; border:1px solid #e7edf3; border-radius:14px; padding:17px; display:flex; flex-direction:column; gap:5px; }
.task-number { font-size:28px; font-weight:800; color:#167d83; }
.daily-task-grid strong { color:#26394c; font-size:14px; }
.daily-task-grid small,.dashboard-data-note,.profile-save-hint { color:#8291a0; font-size:12px; }
.dashboard-data-note { margin:14px 0 0; }
.profile-edit-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:15px; margin-top:16px; }
.profile-edit-grid label,.followup-form-grid label { display:flex; flex-direction:column; gap:7px; color:#526477; font-size:13px; font-weight:600; }
.profile-edit-grid input,.followup-form-grid input,.followup-form-grid textarea { width:100%; box-sizing:border-box; border:1px solid #dce5ed; border-radius:9px; padding:11px 12px; color:#26394c; background:#fff; font:inherit; }
.profile-edit-grid input:focus,.followup-form-grid input:focus,.followup-form-grid textarea:focus { outline:2px solid #c7e7e7; border-color:#5aafb0; }
.profile-wide { grid-column:1/-1; }
.profile-save-hint { margin-top:12px; }
.followup-summary-grid { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:14px; margin-bottom:20px; }
.followup-create-panel { margin-bottom:20px; }
.followup-form-grid { display:grid; grid-template-columns:1.2fr 1fr; gap:14px; margin:16px 0; }
.followup-note-field { grid-column:1/-1; }
.followup-list { display:flex; flex-direction:column; gap:12px; }
.followup-task-card { display:flex; align-items:center; justify-content:space-between; gap:18px; padding:17px; border:1px solid #e8edf2; border-radius:13px; background:#fff; }
.followup-task-main { flex:1; min-width:0; }
.followup-task-title-row { display:flex; align-items:center; flex-wrap:wrap; gap:10px; }
.followup-task-title-row strong { color:#26394c; }
.followup-task-main p { margin:8px 0; color:#647587; font-size:13px; }
.followup-task-main small { color:#8a98a6; }
.followup-status { border-radius:20px; padding:4px 9px; font-size:11px; font-weight:700; }
.followup-status.pending { color:#94651b; background:#fff4dc; }
.followup-status.overdue { color:#b34b4b; background:#fff0ef; }
.followup-status.done { color:#27805e; background:#e8f7ef; }
.followup-action-button { border:1px solid #cfe3e2; background:#f1f9f8; color:#167d83; border-radius:9px; padding:9px 13px; cursor:pointer; white-space:nowrap; }
@media (max-width:760px) { .daily-task-grid,.followup-summary-grid { grid-template-columns:repeat(2,minmax(0,1fr)); } .profile-edit-grid,.followup-form-grid { grid-template-columns:1fr; } .profile-wide,.followup-note-field { grid-column:auto; } .followup-task-card { align-items:flex-start; flex-direction:column; } }



/* 首页全局患者切换 */
.home-patient-switcher { display:flex; align-items:center; justify-content:space-between; gap:20px; margin:0 0 24px; padding:18px 22px; border:1px solid #dce9ed; border-radius:16px; background:linear-gradient(110deg,#f5fbfb 0%,#ffffff 75%); box-shadow:0 8px 24px rgba(32,75,91,.045); }
.home-patient-switcher-copy { display:flex; flex-direction:column; gap:5px; min-width:0; }
.home-patient-switcher-kicker { color:#26958d; font-size:10px; font-weight:800; letter-spacing:1.5px; }
.home-patient-switcher-copy strong { color:#24394d; font-size:17px; }
.home-patient-switcher-copy small { color:#788898; font-size:12px; line-height:1.6; }
.home-patient-switcher-control { display:flex; align-items:center; gap:12px; min-width:270px; }
.home-patient-avatar { display:grid; place-items:center; width:43px; height:43px; flex:0 0 43px; border-radius:13px; background:#dff1ee; color:#167d75; font-size:19px; font-weight:800; }
.home-patient-select-wrap { display:flex; flex:1; flex-direction:column; gap:5px; min-width:0; }
.home-patient-select-wrap select { width:100%; min-width:0; padding:10px 34px 10px 12px; border:1px solid #cddfdf; border-radius:9px; outline:none; background:#fff; color:#26394d; font-size:14px; font-weight:700; cursor:pointer; }
.home-patient-select-wrap select:focus { border-color:#269b91; box-shadow:0 0 0 3px rgba(38,155,145,.12); }
.home-patient-select-wrap small { color:#82909d; font-size:11px; }
@media (max-width:760px) { .home-patient-switcher { align-items:stretch; flex-direction:column; padding:16px; } .home-patient-switcher-control { min-width:0; width:100%; } }

/* 多患者管理中心 */
.patient-management-panel { margin-bottom: 22px; }
.new-patient-form { background: #f6f9fc; border: 1px solid #dfe8f1; border-radius: 14px; padding: 20px; margin: 16px 0; }
.new-patient-form h4 { margin: 0 0 15px; color: #23384d; }
.patient-create-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; margin-bottom: 16px; }
.patient-create-grid label, .patient-list-toolbar { display: flex; flex-direction: column; gap: 7px; color: #526579; font-size: 13px; font-weight: 600; }
.patient-create-grid input, .patient-create-grid select, .patient-list-toolbar input { width: 100%; min-width: 0; border: 1px solid #d8e1eb; border-radius: 9px; padding: 11px 12px; background: white; color: #26394d; outline: none; }
.patient-create-grid input:focus, .patient-create-grid select:focus, .patient-list-toolbar input:focus { border-color: #269b91; box-shadow: 0 0 0 3px rgba(38,155,145,.1); }
.patient-list-toolbar { flex-direction: row; align-items: center; justify-content: space-between; margin: 20px 0 12px; }
.patient-list-toolbar input { max-width: 290px; }
.patient-list-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
.patient-list-card { display: flex; align-items: center; gap: 12px; text-align: left; padding: 13px; border: 1px solid #e3eaf1; border-radius: 12px; background: #fff; cursor: pointer; color: #26394d; transition: .18s ease; }
.patient-list-card:hover { border-color: #83c8c0; background: #f8fcfb; }
.patient-list-card.selected { border-color: #269b91; background: #eff9f7; box-shadow: inset 0 0 0 1px #269b91; }
.patient-list-avatar { width: 40px; height: 40px; flex: 0 0 40px; border-radius: 12px; display: grid; place-items: center; background: #e2f2f0; color: #167d75; font-weight: 800; }
.patient-list-info { display: flex; flex-direction: column; gap: 4px; min-width: 0; }
.patient-list-info strong { font-size: 14px; }
.patient-list-info small { font-size: 11px; color: #7b8998; }
.patient-list-state { margin-left: auto; color: #258c83; font-size: 11px; white-space: nowrap; }
.delete-patient-button { border: 1px solid #f0d5d5; color: #b44f4f; background: #fff8f8; border-radius: 8px; padding: 9px 12px; cursor: pointer; font-size: 12px; }
@media (max-width: 760px) { .patient-create-grid { grid-template-columns: repeat(2, minmax(0,1fr)); } .patient-list-grid { grid-template-columns: 1fr; } .patient-list-toolbar { align-items: stretch; flex-direction: column; } .patient-list-toolbar input { max-width: none; } }



/* 第七轮：血糖日期筛选与健康报告打印 */
.record-filter-bar { display:flex; align-items:flex-end; flex-wrap:wrap; gap:12px; padding:15px 16px; margin-bottom:20px; border:1px solid #e3ecef; border-radius:12px; background:#f8fbfc; }
.record-filter-bar > div { display:flex; flex:1 1 220px; flex-direction:column; gap:5px; }
.record-filter-bar strong { color:#2b4355; font-size:13px; }
.record-filter-bar small { color:#8493a0; font-size:10px; line-height:1.5; }
.record-filter-bar label { display:flex; flex-direction:column; gap:5px; color:#607386; font-size:11px; }
.record-filter-bar input { border:1px solid #d8e3e9; border-radius:8px; padding:9px 10px; background:#fff; color:#30465a; }
.filter-clear-button,.report-print-button { border:1px solid #cfe3e2; border-radius:8px; padding:9px 13px; background:#f0f8f7; color:#187d78; font-weight:650; cursor:pointer; }
.analysis-header-actions { display:flex; align-items:center; flex-wrap:wrap; gap:10px; }
.report-patient-strip { display:flex; flex-wrap:wrap; gap:10px 18px; padding:13px 16px; margin:0 0 18px; border:1px solid #e6edf1; border-radius:10px; background:#f8fafc; color:#627487; font-size:12px; }
.report-patient-strip strong { color:#263e52; font-size:14px; }
@media print {
  body { background:#fff !important; }
  .top-navigation,.health-banner,.topbar,.report-print-button { display:none !important; }
  .app,.main,.analysis-page { width:100% !important; max-width:none !important; margin:0 !important; padding:0 !important; box-shadow:none !important; background:#fff !important; }
  .panel,.analysis-summary-card { break-inside:avoid; box-shadow:none !important; }
  .analysis-page { display:block !important; }
  @page { size:A4; margin:14mm; }
}
@media (max-width:700px) { .record-filter-bar { align-items:stretch; flex-direction:column; } .record-filter-bar > div { flex-basis:auto; } .record-filter-bar label,.record-filter-bar input { width:100%; box-sizing:border-box; } .analysis-header-actions { align-items:flex-start; flex-direction:column; } }

/* 第八轮：智能异常预警中心 */
.alert-center-panel { margin:22px 0; padding:22px; }
.alert-count-badge { padding:6px 11px; border-radius:20px; background:#edf4f7; color:#557083; font-size:12px; font-weight:750; white-space:nowrap; }
.alert-count-badge.urgent { background:#fff0ed; color:#b64e3f; }
.alert-center-list { display:flex; flex-direction:column; gap:10px; }
.alert-center-item { display:flex; align-items:center; gap:12px; padding:13px 15px; border:1px solid #f0e2c9; border-radius:11px; background:#fffaf1; }
.alert-center-item.high { border-color:#f0d1ce; background:#fff5f3; }
.alert-center-mark { display:grid; place-items:center; width:28px; height:28px; flex:0 0 28px; border-radius:50%; background:#f7e6c8; color:#94651b; font-weight:800; }
.alert-center-item.high .alert-center-mark { background:#f6d9d5; color:#ae493e; }
.alert-center-copy { display:flex; flex:1; min-width:0; flex-direction:column; gap:4px; }
.alert-center-copy strong { color:#34495b; font-size:13px; }
.alert-center-copy small { color:#7c8995; font-size:11px; line-height:1.5; }
.alert-action-button { border:1px solid #d7e4e8; border-radius:8px; padding:8px 11px; background:#fff; color:#267d80; font-size:11px; font-weight:700; cursor:pointer; white-space:nowrap; }
.alert-empty-state { display:flex; align-items:center; gap:12px; padding:18px; border:1px solid #dcece5; border-radius:11px; background:#f5fbf8; }
.alert-empty-state > span { display:grid; place-items:center; width:32px; height:32px; border-radius:50%; background:#dff1e7; color:#27805e; font-weight:800; }
.alert-empty-state div { display:flex; flex-direction:column; gap:4px; }
.alert-empty-state strong { color:#35604b; font-size:13px; }
.alert-empty-state small { color:#82958a; font-size:11px; }
@media (max-width:650px) { .alert-center-item { align-items:flex-start; flex-wrap:wrap; } .alert-center-copy { flex-basis:calc(100% - 45px); } .alert-action-button { margin-left:40px; } .alert-center-panel { padding:16px; } }



/* 第九轮综合升级：电子档案、长期管理计划、FHIR、时间线与操作日志 */
.fhir-export-row{display:flex;align-items:center;justify-content:space-between;gap:18px;margin-top:22px;padding:18px 20px;border:1px solid #dce9ed;border-radius:14px;background:#f4faf9}.fhir-export-row>div{display:flex;flex-direction:column;gap:6px}.fhir-export-row strong{color:#1e4656}.fhir-export-row small{color:#718596;line-height:1.6}.advanced-analysis-grid{margin-top:20px}.risk-assessment-list{margin:0;padding:0;list-style:none;display:grid;gap:12px}.risk-assessment-list li{position:relative;padding:13px 14px 13px 34px;border-radius:10px;background:#f5f8fb;color:#40566a;line-height:1.65;font-size:13px}.risk-assessment-list li:before{content:'!';position:absolute;left:13px;top:12px;width:16px;height:16px;border-radius:50%;display:grid;place-items:center;background:#e6f0f4;color:#2d7180;font-weight:800}.patient-timeline,.activity-log-list{display:grid;gap:0}.timeline-item,.activity-log-item{display:flex;gap:12px;position:relative;padding:0 0 17px}.timeline-item:not(:last-child):before,.activity-log-item:not(:last-child):before{content:'';position:absolute;left:5px;top:13px;bottom:0;width:1px;background:#dce7ed}.timeline-dot{width:11px;height:11px;border-radius:50%;background:#45a99d;border:2px solid #dff3ef;flex-shrink:0;margin-top:4px;z-index:1}.timeline-item>div,.activity-log-item>div{display:flex;flex-direction:column;gap:5px;min-width:0}.timeline-item strong,.activity-log-item strong{font-size:13px;color:#30495d}.timeline-item small,.activity-log-item small{font-size:11px;color:#8191a0;line-height:1.5}.care-plan-panel{margin-bottom:20px}.care-plan-create-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;margin:18px 0}.care-plan-create-grid label,.followup-feedback-grid label{display:flex;flex-direction:column;gap:7px;color:#526b7e;font-size:12px;font-weight:650}.care-plan-create-grid input,.care-plan-create-grid select,.followup-feedback-grid input{width:100%;padding:11px 12px;border:1px solid #dce5eb;border-radius:9px;background:#fff;color:#31485b;outline:none}.care-plan-list{display:grid;gap:10px;margin-top:18px}.care-plan-item{display:flex;align-items:center;gap:14px;padding:14px;border:1px solid #e5edf1;border-radius:12px}.care-plan-item>div{display:flex;flex-direction:column;gap:5px;flex:1;min-width:0}.care-plan-item strong{font-size:13px;color:#29465a}.care-plan-item span,.care-plan-item small{font-size:11px;color:#7b8e9e}.followup-feedback-grid{display:grid;grid-template-columns:1fr 1fr auto;align-items:end;gap:10px;margin-top:12px}.followup-feedback-grid .text-button{white-space:nowrap;padding:10px}.activity-log-panel{margin-top:18px}.activity-log-list{margin-top:16px}.activity-log-item{padding-bottom:14px}.profile-edit-grid textarea{width:100%;padding:11px 12px;border:1px solid #dce5eb;border-radius:9px;resize:vertical;font:inherit}.profile-edit-grid label{min-width:0}@media(max-width:760px){.fhir-export-row{align-items:flex-start;flex-direction:column}.care-plan-create-grid,.followup-feedback-grid{grid-template-columns:1fr}.care-plan-item{align-items:flex-start;flex-wrap:wrap}.followup-feedback-grid .text-button{justify-self:start}}


/* 第十轮：医生工作台、跨患者管理队列与数据交换中心 */
.doctor-kpi-grid{margin-bottom:20px}.doctor-workbench-grid{display:grid;grid-template-columns:minmax(0,1.7fr) minmax(250px,.8fr);gap:18px;margin-bottom:18px}.doctor-patient-list{display:grid;gap:0}.doctor-patient-row{display:flex;align-items:center;gap:12px;padding:14px 0;border-bottom:1px solid #edf1f4}.doctor-patient-row:last-child{border-bottom:0}.doctor-patient-main{display:flex;flex:1;min-width:0;flex-direction:column;gap:5px}.doctor-patient-main strong{font-size:13px;color:#2d4659}.doctor-patient-main strong small{font-size:10px;color:#8292a0;font-weight:500;margin-left:5px}.doctor-patient-main span,.doctor-patient-main>small{font-size:11px;color:#77899a}.doctor-state-pill{padding:5px 9px;border-radius:20px;background:#edf7f2;color:#348064;font-size:10px;font-weight:750;white-space:nowrap}.doctor-state-pill.watch{background:#fff6e8;color:#9a6c20}.doctor-state-pill.priority{background:#fff0ed;color:#b34f43}.doctor-quick-stat{display:flex;justify-content:space-between;align-items:center;padding:15px 0;border-bottom:1px solid #edf1f4;color:#687e8e;font-size:12px}.doctor-quick-stat strong{font-size:23px;color:#2b4a5c}.doctor-shortcuts{display:grid;gap:9px;margin-top:18px}.doctor-shortcuts button{width:100%}.doctor-alert-list{display:grid;gap:9px}.doctor-alert-row{display:flex;align-items:center;gap:12px;padding:13px;border:1px solid #f0e4d1;border-radius:11px;background:#fffbf4}.doctor-alert-symbol{display:grid;place-items:center;width:27px;height:27px;flex:0 0 27px;border-radius:50%;background:#f8e8c9;color:#9b6a1e;font-weight:800}.doctor-alert-row>div{flex:1;min-width:0}.doctor-alert-row strong{font-size:12px;color:#405466}.doctor-alert-row p{margin:5px 0 0;color:#7a8995;font-size:11px;line-height:1.6}.trend-comparison-strip{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin:16px 0;padding:14px;border:1px solid #e2ecee;border-radius:11px;background:#f7fbfb}.trend-comparison-strip>div{display:flex;flex-direction:column;gap:4px}.trend-comparison-strip span{font-size:10px;color:#7a8c98}.trend-comparison-strip strong{font-size:19px;color:#2d5960}.trend-comparison-strip p{grid-column:1/-1;margin:0;color:#667b88;font-size:11px;line-height:1.6}.data-center-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:18px;margin:18px 0}.data-center-grid .panel{margin:0}.data-center-icon{display:grid;place-items:center;width:46px;height:46px;margin-bottom:14px;border-radius:13px;background:#e9f4f3;color:#287d79;font-size:12px;font-weight:850;letter-spacing:.3px}.data-center-grid h3{margin:0 0 8px;color:#2c4559}.data-center-grid p{min-height:60px;color:#778896;font-size:12px;line-height:1.7}.file-import-label{display:flex;align-items:center;justify-content:center;margin-top:10px;padding:10px 13px;border:1px dashed #a9c9c8;border-radius:9px;background:#f7fbfb;color:#287d79;font-size:12px;font-weight:700;cursor:pointer}.file-import-label input{display:none}.import-status-panel{margin-bottom:18px}.data-kpi-text{font-size:18px!important;line-height:1.4;overflow-wrap:anywhere}@media(max-width:850px){.doctor-workbench-grid{grid-template-columns:1fr}.doctor-patient-row{align-items:flex-start;flex-wrap:wrap}.doctor-patient-main{flex-basis:calc(100% - 60px)}.doctor-state-pill{margin-left:50px}.data-center-grid{grid-template-columns:1fr}}@media(max-width:560px){.trend-comparison-strip{grid-template-columns:1fr 1fr}.trend-comparison-strip p{grid-column:1/-1}.doctor-patient-row .text-button{margin-left:50px}}



/* 第十一轮：减少首页重复信息，统一层级与操作体验 */
.main {
  width: min(100%, 1540px);
  margin: 0 auto;
  padding: 0 clamp(18px, 3vw, 42px) 42px;
}
.top-navigation {
  position: sticky;
  top: 0;
  z-index: 30;
  box-shadow: 0 5px 20px rgba(20, 49, 66, .07);
}
.health-banner {
  width: min(calc(100% - 2 * clamp(18px, 3vw, 42px)), 1456px);
  margin: 26px auto 24px;
  min-height: 218px;
  padding: 34px clamp(24px, 4vw, 48px);
  border-radius: 20px;
}
.health-banner .banner-content h1 { font-size: clamp(27px, 3vw, 35px); letter-spacing: -.6px; }
.topbar {
  justify-content: flex-start;
  text-align: left;
  margin: 26px 0 22px;
  padding: 0 0 16px;
  border-bottom: 1px solid #e7edf1;
}
.topbar > div:first-child { text-align: left; }
.topbar h1 { font-size: 25px; letter-spacing: -.3px; margin: 0 0 5px; }
.topbar p { font-size: 12px; letter-spacing: 0; }
.dashboard { max-width: 1450px; }
.dashboard-heading { display: none; }
.home-patient-switcher { margin-top: 2px; margin-bottom: 22px; }
.section-heading { margin-top: 8px; }
.metric-card, .dashboard-panel, .panel, .analysis-summary-card {
  box-shadow: 0 5px 18px rgba(35, 61, 79, .035);
}
.metric-card { transition: transform .18s ease, box-shadow .18s ease; }
.metric-card:hover { transform: translateY(-2px); box-shadow: 0 9px 24px rgba(35, 61, 79, .075); }
button, input, select, textarea { -webkit-tap-highlight-color: transparent; }
button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible, .file-import-label:focus-within {
  outline: 3px solid rgba(38, 155, 145, .25);
  outline-offset: 2px;
}
button:disabled { opacity: .55; cursor: not-allowed; }
@media (max-width: 760px) {
  .main { padding: 0 16px 28px; }
  .health-banner { width: calc(100% - 32px); margin: 16px auto 18px; min-height: 0; padding: 25px 22px; gap: 14px; }
  .health-banner .banner-content h1 { font-size: 25px; line-height: 1.35; }
  .health-banner .banner-content p { font-size: 12px; }
  .health-banner .banner-visual { transform: scale(.82); transform-origin: right center; margin-right: -12px; }
  .banner-bottom { flex-wrap: wrap; gap: 7px; margin-top: 16px; }
  .banner-bottom span { padding: 6px 9px; font-size: 10px; }
  .topbar { margin: 18px 0 16px; padding-bottom: 12px; }
  .topbar h1 { font-size: 22px; }
  .home-patient-switcher { align-items: flex-start; flex-direction: column; padding: 16px; }
  .home-patient-switcher-control { width: 100%; }
}
@media (max-width: 480px) {
  .health-banner { align-items: flex-start; }
  .health-banner .banner-visual { display: none; }
  .health-banner .banner-content { max-width: none; }
  .dashboard-stats { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .metric-card { min-width: 0; }
  .metric-number { overflow-wrap: anywhere; }
  .section-heading { align-items: flex-start; gap: 8px; }
  .section-heading h3 { font-size: 16px; }
}
</style>
