# 🤝 Contributing to Synaptik

Thank you for considering contributing to Synaptik! We welcome contributions from everyone, whether you're a seasoned developer or just getting started.

## 📋 Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)

---

## 📜 Code of Conduct

This project adheres to a Code of Conduct. By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

### Our Standards
- **Be Respectful**: Treat everyone with respect and kindness
- **Be Inclusive**: Welcome people of all backgrounds and experience levels
- **Be Collaborative**: Work together towards common goals
- **Be Constructive**: Provide helpful feedback and suggestions

---

## 🚀 Getting Started

### Prerequisites
- **Java 21+** for backend development
- **Node.js 18+** for frontend and MCP server
- **Docker** for database and full-stack deployment
- **Git** for version control

### Quick Setup
```bash
# Clone the repository
git clone https://github.com/Dukeroyahl/synaptik.git
cd synaptik

# Run initial setup
./scripts/synaptik.sh setup

# Start development environment
./scripts/synaptik.sh dev
```

---

## 🛠️ Development Setup

### Architecture Overview
```
synaptik/
├── client/          # React frontend (TypeScript)
├── server/          # Java/Quarkus backend  
├── mcp-server/      # Node.js MCP bridge
├── docs/            # Documentation
└── scripts/         # Development tools
```

### Development Environment
```bash
# Start all services for development
npm run dev

# Individual services
npm run client:dev    # Frontend only
npm run server:dev    # Backend only

# Database management
npm run mongo:start   # Start MongoDB
npm run mongo:status  # Check status
```

### Development URLs
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8080
- **API Docs**: http://localhost:8080/q/swagger-ui
- **Dev UI**: http://localhost:8080/q/dev-ui

---

## 🤝 How to Contribute

### 🐛 Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates.

**Bug Report Template:**
```markdown
**Describe the bug**
A clear description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What you expected to happen.

**Screenshots**
If applicable, add screenshots.

**Environment:**
- OS: [e.g. macOS, Windows, Linux]
- Browser: [e.g. Chrome, Firefox, Safari]
- Synaptik version: [e.g. 1.0.0]
- Docker version: [if using Docker]
```

### 💡 Suggesting Features

Feature requests are welcome! Please provide:

**Feature Request Template:**
```markdown
**Is your feature request related to a problem?**
A clear description of the problem.

**Describe the solution you'd like**
A clear description of what you want to happen.

**Describe alternatives you've considered**
Alternative solutions or features considered.

**Additional context**
Any other context, mockups, or examples.
```

### 💻 Code Contributions

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### 📚 Documentation Contributions

Documentation improvements are always welcome:
- Fix typos or unclear explanations
- Add examples or tutorials
- Improve API documentation
- Update setup instructions

---

## 🔄 Pull Request Process

### Before Submitting
1. **Update** the README.md with details of interface changes
2. **Update** the version numbers following [SemVer](https://semver.org/)
3. **Ensure** all tests pass and code follows style guidelines
4. **Add** tests for new functionality

### PR Guidelines
- **Use clear, descriptive titles**
- **Reference related issues** (e.g., "Fixes #123")
- **Provide detailed description** of changes
- **Include screenshots** for UI changes
- **Test thoroughly** in development environment

### Review Process
1. **Automated checks** must pass (tests, linting, security)
2. **Code review** by maintainers
3. **Manual testing** if applicable
4. **Merge** once approved

---

## 📋 Coding Standards

### Frontend (TypeScript/React)

**Code Style:**
```typescript
// Use functional components with hooks
const TaskCard: React.FC<TaskCardProps> = ({ task, onUpdate }) => {
  const [isEditing, setIsEditing] = useState(false);
  
  // Event handlers with clear names
  const handleTaskComplete = useCallback(() => {
    onUpdate({ ...task, completed: true });
  }, [task, onUpdate]);

  return (
    <Card className="task-card">
      {/* Component content */}
    </Card>
  );
};
```

**Naming Conventions:**
- **Components**: PascalCase (`TaskCard`)
- **Files**: kebab-case (`task-card.tsx`)
- **Variables**: camelCase (`isEditing`)
- **Constants**: UPPER_SNAKE_CASE (`API_BASE_URL`)

**Import Organization:**
```typescript
// 1. React and external libraries
import React, { useState, useCallback } from 'react';
import { Card, Button } from '@mui/material';

// 2. Internal utilities and services
import { taskService } from '../services/taskService';
import { formatDate } from '../utils/dateUtils';

// 3. Types and interfaces
import type { Task, TaskUpdateInput } from '../types';

// 4. Relative imports
import './TaskCard.css';
```

### Backend (Java/Quarkus)

**Code Style:**
```java
@Path("/api/tasks")
@ApplicationScoped
public class TaskController {
    
    @Inject
    TaskService taskService;
    
    @GET
    @Produces(MediaType.APPLICATION_JSON)
    public Uni<List<TaskDTO>> getAllTasks(
            @QueryParam("status") String status,
            @QueryParam("project") String project) {
        return taskService.findTasks(status, project)
            .map(this::mapToDTO);
    }
    
    private TaskDTO mapToDTO(Task task) {
        return TaskDTO.builder()
            .id(task.getId())
            .title(task.getTitle())
            .completed(task.isCompleted())
            .build();
    }
}
```

**Naming Conventions:**
- **Classes**: PascalCase (`TaskService`)
- **Methods**: camelCase (`findAllTasks`)
- **Variables**: camelCase (`taskList`)
- **Constants**: UPPER_SNAKE_CASE (`DEFAULT_PAGE_SIZE`)
- **Packages**: lowercase (`org.dukeroyahl.synaptik.service`)

### Database

**Collection/Table Naming:**
- Use lowercase with underscores: `user_tasks`, `project_settings`
- Singular nouns: `task` not `tasks`

**Field Naming:**
- camelCase for MongoDB: `createdAt`, `isCompleted`
- snake_case for SQL: `created_at`, `is_completed`

---

## 🧪 Testing

### Frontend Testing

**Unit Tests:**
```bash
cd client
npm test                    # Run all tests
npm run test:watch         # Watch mode
npm run test:coverage      # With coverage
```

**Test Structure:**
```typescript
describe('TaskCard Component', () => {
  const mockTask: Task = {
    id: '1',
    title: 'Test task',
    completed: false,
    createdAt: new Date()
  };

  it('should render task title', () => {
    render(<TaskCard task={mockTask} onUpdate={jest.fn()} />);
    expect(screen.getByText('Test task')).toBeInTheDocument();
  });

  it('should call onUpdate when completed', async () => {
    const mockUpdate = jest.fn();
    render(<TaskCard task={mockTask} onUpdate={mockUpdate} />);
    
    await userEvent.click(screen.getByRole('checkbox'));
    expect(mockUpdate).toHaveBeenCalledWith({
      ...mockTask,
      completed: true
    });
  });
});
```

### Backend Testing

**Unit Tests:**
```bash
cd server
./gradlew test                    # Run all tests
./gradlew test --continuous      # Watch mode
./gradlew test jacocoTestReport  # With coverage
```

**Test Structure:**
```java
@QuarkusTest
@TestMethodOrder(OrderAnnotation.class)
class TaskServiceTest {
    
    @Inject
    TaskService taskService;
    
    @Test
    @Order(1)
    void shouldCreateTask() {
        TaskCreateDTO createDTO = TaskCreateDTO.builder()
            .title("Test task")
            .description("Test description")
            .build();
            
        Uni<TaskDTO> result = taskService.createTask(createDTO);
        
        assertThat(result.await().indefinitely())
            .satisfies(task -> {
                assertThat(task.getTitle()).isEqualTo("Test task");
                assertThat(task.isCompleted()).isFalse();
            });
    }
}
```

### Integration Tests

```bash
# Run full integration test suite
./scripts/synaptik.sh test

# Backend integration tests
cd server && ./gradlew integrationTest

# Frontend E2E tests (if configured)
cd client && npm run test:e2e
```

---

## 📚 Documentation

### Code Documentation

**TypeScript/JSDoc:**
```typescript
/**
 * Updates a task with the provided changes
 * @param taskId - The unique identifier of the task
 * @param updates - Partial task object with fields to update
 * @returns Promise resolving to the updated task
 * @throws {TaskNotFoundError} When task doesn't exist
 */
export const updateTask = async (
  taskId: string, 
  updates: Partial<Task>
): Promise<Task> => {
  // Implementation
};
```

**Java/Javadoc:**
```java
/**
 * Service for managing task operations including CRUD and business logic.
 * 
 * <p>This service handles task lifecycle management, validation, and 
 * coordination with external systems.</p>
 * 
 * @author Synaptik Team
 * @since 1.0.0
 */
@ApplicationScoped
public class TaskService {
    
    /**
     * Creates a new task with the provided details.
     * 
     * @param createDTO the task creation data
     * @return a Uni containing the created task
     * @throws ValidationException if the input data is invalid
     */
    public Uni<TaskDTO> createTask(TaskCreateDTO createDTO) {
        // Implementation
    }
}
```

### API Documentation

We use OpenAPI/Swagger for API documentation:
- **Add annotations** to REST endpoints
- **Include examples** in request/response schemas
- **Document error codes** and status codes
- **Test documentation** via Swagger UI

### README Updates

When adding features:
1. **Update feature list** in main README
2. **Add setup instructions** if needed
3. **Include usage examples**
4. **Update screenshots** for UI changes

---

## 🏗️ Project Structure

### Adding New Features

**Frontend Component:**
```
client/src/components/
├── NewFeature/
│   ├── index.ts                 # Export barrel
│   ├── NewFeature.tsx          # Main component
│   ├── NewFeature.test.tsx     # Unit tests
│   ├── NewFeature.stories.tsx  # Storybook stories
│   └── styles.module.css       # Component styles
```

**Backend Service:**
```
server/src/main/java/org/dukeroyahl/synaptik/
├── controller/
│   └── NewFeatureController.java
├── service/
│   └── NewFeatureService.java
├── model/
│   └── NewFeature.java
├── dto/
│   ├── NewFeatureDTO.java
│   └── NewFeatureCreateDTO.java
└── repository/
    └── NewFeatureRepository.java
```

### Database Migrations

For schema changes:
1. **Create migration script** in `server/src/main/resources/migrations/`
2. **Update data models** to reflect changes
3. **Add compatibility tests** for existing data
4. **Document breaking changes** in CHANGELOG

---

## 🚀 Release Process

### Version Bumping
We follow [Semantic Versioning](https://semver.org/):
- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Release Checklist
- [ ] All tests pass
- [ ] Documentation updated
- [ ] CHANGELOG updated
- [ ] Version bumped in package.json
- [ ] Docker images built and tagged
- [ ] Release notes prepared

---

## 💬 Communication

### GitHub Discussions
Use [GitHub Discussions](https://github.com/Dukeroyahl/Synaptik/discussions) for:
- **Questions** about usage or development
- **Ideas** for new features or improvements
- **Show and tell** - sharing your Synaptik setups
- **General** discussion about the project

### Issue Labels

**Type Labels:**
- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Improvements or additions to docs
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention is needed

**Priority Labels:**
- `priority: high` - Critical issues
- `priority: medium` - Important issues
- `priority: low` - Nice to have

**Component Labels:**
- `frontend` - React/TypeScript issues
- `backend` - Java/Quarkus issues
- `mcp-server` - MCP integration issues
- `docker` - Container/deployment issues
- `docs` - Documentation issues

---

## 🏆 Recognition

Contributors are recognized in:
- **Contributors section** of README
- **Release notes** for significant contributions
- **Hall of fame** for major contributors

Thank you for contributing to Synaptik! 🚀

---

## 📞 Getting Help

If you need help:
1. **Check existing documentation** and issues
2. **Search GitHub Discussions**
3. **Create a new discussion** for questions
4. **Join our community** channels (if available)

**Contact:**
- 📧 Email: [maintainers@synaptik.dev](mailto:maintainers@synaptik.dev)
- 💬 Discussions: [GitHub Discussions](https://github.com/Dukeroyahl/Synaptik/discussions)
- 🐛 Issues: [GitHub Issues](https://github.com/Dukeroyahl/Synaptik/issues)
