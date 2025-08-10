
# 🗂️ Project and Task Statuses in Synaptik

<p align="center">
	<img src="https://img.shields.io/badge/Status-Guide-blueviolet?style=for-the-badge" alt="Status Guide"/>
</p>

This page explains the different statuses available for Projects and Tasks in Synaptik, and how they relate to each other throughout the project lifecycle.

---

## 🚦 Project Statuses

| Status         | Meaning                                                                 |
|:--------------:|:-----------------------------------------------------------------------|
| 📝 **PLANNING** | The project is being defined, scoped, or is in the initial setup phase. |
| 🚀 **ACTIVE**   | The project is currently in progress.                                   |
| ✅ **COMPLETED**| The project has been finished. All major deliverables are done.         |
| ⏸️ **ON_HOLD**  | The project is temporarily paused. No active work is being done.        |

---

## 📋 Task Statuses

| Status           | Meaning                                                                 |
|:----------------:|:-----------------------------------------------------------------------|
| ⏳ **PENDING**    | The task is created but not yet started. In backlog or waiting.         |
| 🔄 **STARTED**    | Work on the task is in progress.                                        |
| 🟢 **COMPLETED**  | The task is finished and all acceptance criteria are met.               |
| 🗑️ **DELETED**    | The task has been removed or is no longer relevant.                     |

---

## 🔗 Status Relationships & Workflow

- When a Project is <span style="color:#6c63ff;">**PLANNING**</span>, most of its Tasks will be <span style="color:#f0ad4e;">**PENDING**</span>.
- When a Project is <span style="color:#007bff;">**ACTIVE**</span>, Tasks can be <span style="color:#f0ad4e;">**PENDING**</span>, <span style="color:#17a2b8;">**STARTED**</span>, or <span style="color:#28a745;">**COMPLETED**</span>.
- When a Project is <span style="color:#ffc107;">**ON_HOLD**</span>, all Tasks should be paused. No new work should be started, but existing task statuses remain unchanged.
- When a Project is <span style="color:#28a745;">**COMPLETED**</span>, all Tasks should ideally be <span style="color:#28a745;">**COMPLETED**</span> or <span style="color:#6c757d;">**DELETED**</span>.

### 🛠️ Example Workflow

1. Project is created in **PLANNING** status. Tasks are added as **PENDING**.
2. Project moves to **ACTIVE**. Team members start tasks (**STARTED**), complete them (**COMPLETED**), or remove them (**DELETED**).
3. If the project is paused, status changes to **ON_HOLD**. No new tasks are started.
4. When all deliverables are done, project status is set to **COMPLETED**. All tasks should be **COMPLETED** or **DELETED**.

---

## 🖼️ Visual Summary

<table>
	<tr>
		<th>Project Status</th>
		<th>Allowed Task Statuses</th>
	</tr>
	<tr>
		<td>📝 <b>PLANNING</b></td>
		<td>⏳ <b>PENDING</b></td>
	</tr>
	<tr>
		<td>🚀 <b>ACTIVE</b></td>
		<td>⏳ <b>PENDING</b>, 🔄 <b>STARTED</b>, 🟢 <b>COMPLETED</b></td>
	</tr>
	<tr>
		<td>⏸️ <b>ON_HOLD</b></td>
		<td><i>No new work; statuses frozen</i></td>
	</tr>
	<tr>
		<td>✅ <b>COMPLETED</b></td>
		<td>🟢 <b>COMPLETED</b>, 🗑️ <b>DELETED</b></td>
	</tr>
</table>

---

## 📝 Notes

- Task status changes do not automatically change project status, but project status may restrict what can be done with tasks.
- It is recommended to review all tasks before marking a project as **COMPLETED**.
- Deleting a project will also remove all associated tasks.

---

<p align="center">
	<i>For more details, see the <a href="../Synaptik/README.md">API documentation</a> or contact the Synaptik team.</i>
</p>
