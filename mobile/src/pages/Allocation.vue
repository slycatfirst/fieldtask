<template>
  <!-- Верхний контроллер -->
  <div class="flex flex-row gap-4 justify-end pb-3">
    <Button variant="outline" @click="collapse">Collapse All</Button>
    <Button variant="outline" @click="expand">Expand All</Button>
    <Button variant="outline" theme="blue" @click="addProject">Add Project</Button>
  </div>

  <!-- Список проектов -->
  <div v-for="(p, index) in projectAllocationResource.data" :key="p.name" class="pt-3">
    <div 
      :class="[
        'flex gap-3 items-center pt-2 pb-2 pl-3 pr-3 border-2 border-[#D6E1F9] cursor-pointer',
        p.dropdown ? 'bg-[#adbde0] rounded-t-md' : 'rounded-md'
      ]" 
      @click="projectSelected(index)"
    >
      <FeatherIcon class="w-6 h-6" :name="p.dropdown ? 'chevron-down' : 'chevron-right'" />
      <p class="font-semibold">{{ p.project_name }}</p>
    </div>

    <!-- Вложенные действия / участники -->
    <div v-if="p.dropdown" class="pt-3 pb-3 pl-4 pr-4 border-2 border-[#D6E1F9] rounded-b-md bg-[#D6E1F9]">
      
      <!-- Список участников -->
      <TeamMembers :members="p.members" />

      <!-- Кнопки действий внутри проекта -->
      <div class="flex gap-2 pt-2">
        <Button variant="outline" size="sm" @click.stop="addTask(p)">Add Task</Button>
        <Button variant="outline" size="sm" @click.stop="viewTasks(p)">View Tasks</Button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { createResource, FeatherIcon, Button } from 'frappe-ui';
import { sessionResource } from '../data/session'
import TeamMembers from './TeamMembers.vue';

const employee = sessionResource.data.employee_id

// Ресурс с проектами
const projectAllocationResource = createResource({
  url: 'projectit.api.get_project_allocation',
  transform(data) {
    return data.map(d => ({
      ...d,
      members: JSON.parse(d.members),
      dropdown: false // по умолчанию закрыт
    }));
  },
  auto: true
});

// Развернуть/свернуть проект
function projectSelected(index) {
  projectAllocationResource.data[index].dropdown = !projectAllocationResource.data[index].dropdown;
}

// Развернуть/свернуть все
function expand() {
  projectAllocationResource.data.forEach(d => d.dropdown = true);
}

function collapse() {
  projectAllocationResource.data.forEach(d => d.dropdown = false);
}

// Заглушки кнопок
function addProject() {
  console.log('Add Project clicked');
}

function addTask(project) {
  console.log('Add Task to project:', project.project_name);
}

function viewTasks(project) {
  console.log('View Tasks of project:', project.project_name);
}
</script>
