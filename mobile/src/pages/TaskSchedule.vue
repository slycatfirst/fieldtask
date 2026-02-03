<template>
  <div class="pl-3 pr-3 pt-5">
    <ListView
      :listData="tasksResource"
      :header="tasksHeader"
      buttonName="Details"
      @click-event="taskSelected"
    />
  </div>

  <Dialog
    v-model="showTaskDetails"
    :options="{
      actions: [{
        label: 'OK',
        variant: 'solid',
        onClick: () => showTaskDetails = false,
      }],
    }"
  >
    <template #body-title>
      <p class="font-mono font-bold text-xl">
        {{ selectedTask?.subject }}
      </p>
    </template>

    <template #body-content>
      <div class="space-y-3">
        <div>
          <b>Status:</b> {{ selectedTask?.status }}
        </div>
        <div v-if="selectedTask?.priority">
          <b>Priority:</b> {{ selectedTask.priority }}
        </div>
        <div v-if="selectedTask?.exp_end_date">
          <b>Due:</b> {{ selectedTask.exp_end_date }}
        </div>

        <div class="bg-white p-3 rounded border">
          <div
            v-if="selectedTask?.description"
            v-html="selectedTask.description"
          />
          <div v-else class="text-gray-400">
            No description
          </div>
        </div>
      </div>
    </template>
  </Dialog>
</template>
<script setup>
import { createResource, Dialog } from 'frappe-ui'
import { ref, inject } from 'vue'
import ListView from '../components/ListView.vue'
import { sessionResource } from '../data/session'

const employee = sessionResource.data.employee_id

const tasksHeader = ref([
  'Task',
  'Project',
  'Status',
])

const showTaskDetails = ref(false)
const selectedTask = ref(null)

const tasksResource = createResource({
  url: 'projectit.api.get_employee_tasks',
  makeParams() {
    return {
      employee_id: employee,
    }
  },
  auto: true,
})

function taskSelected(row) {
  selectedTask.value = row
  showTaskDetails.value = true
}
</script>
