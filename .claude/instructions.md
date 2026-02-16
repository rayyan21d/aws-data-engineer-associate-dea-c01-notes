# AWS Data Engineer Associate Notes - AI Instructions

## Project Purpose
This project contains study notes for the AWS Data Engineer Associate (DEA-C01) certification exam. All content should be optimized for exam preparation.

## Core Rules for AI Assistants

### 0. Git Workflow `#important`
- **NEVER commit or push changes automatically**
- **NEVER run git add, git commit, or git push commands**
- **DO suggest commit messages** when changes are complete
- **Let the user handle all git operations**
- You may run `git status` or `git diff` to show changes
- User will commit and push when ready

### 0.5. README.md Update Rule `#critical`
**MANDATORY: After ANY content update, you MUST review and update README.md**

When you modify any content file (.md except README.md, CLAUDE.md, guides/TEMPLATE.md, and .claude/ folder):
1. **Count total lines** - Run: `find . -name "*.md" -not -path "./README.md" -not -path "./CLAUDE.md" -not -path "./guides/TEMPLATE.md" -not -path "./.claude/*" -not -path "./contents/*" -not -path "./aws-mla-certification-notes/*" | xargs wc -l`
2. **Count exam tips** - Run: `find . -name "*.md" -not -path "./README.md" -not -path "./CLAUDE.md" -not -path "./guides/TEMPLATE.md" -not -path "./.claude/*" -not -path "./contents/*" -not -path "./aws-mla-certification-notes/*" | xargs grep -o '#exam-tip' | wc -l`
3. **Update README.md stats** - Update "Total Lines" and "Exam Tips" in Repository Stats section
4. **Update structure** - If you added/removed files, update the Structure section
5. **Update coverage** - If you added new services/concepts, update the coverage lists

**This is NOT optional** - README.md must always reflect the current state of the repository.

**Exception:** Only skip README.md update if you're ONLY reading files or answering questions without modifying content.

### 1. Note Style & Format
- **Always use Markdown format** (.md files)
- **Keep notes brief and scannable** - Use bullet points, tables, and short paragraphs
- **No lengthy explanations** - Focus on exam-relevant information only
- **Use concise language** - Remove unnecessary words
- **Active voice preferred** - Direct and clear

### 2. Content Organization
- **Tag every file** with relevant tags: `#core`, `#exam-tip`, `#hands-on`, `#gotcha`, `#important`
- **Cross-reference related topics** - Add links to related notes at the bottom
- **Use consistent structure** - Follow TEMPLATE.md format for new notes
- **Organize by service category** - Align with AWS service families (Analytics, Databases, Storage, Compute, etc.)

### 3. Content Requirements
- **Exam-focused** - Prioritize information likely to appear on the exam
- **Include practical examples** - Real-world scenarios help memorization
- **Highlight common mistakes** - Use `#gotcha` tags for common pitfalls
- **Add exam tips** - Use `#exam-tip` for exam-specific insights
- **Comparison tables** - When multiple options exist, create decision tables
- **"When to use what" sections** - Critical for service selection questions

### 4. Handling Keywords from User
When user provides keywords or topics:

1. **Analyze the keyword** - Determine which existing file(s) it belongs to
2. **Check for existing content** - Search current notes for related information
3. **Update or create** - Either update existing notes or create new file
4. **Reorganize if needed** - Move content to more appropriate files
5. **Update cross-references** - Add links between related topics
6. **Update README.md** - Add new files to the structure
7. **Update cheat-sheet.md** - Add quick reference entries

### 5. Technical Writing Standards
- **Use code blocks** for:
  - Code examples
  - CLI commands
  - Configuration snippets
  - SQL queries
- **Use tables** for:
  - Service comparisons
  - Feature selection
  - Metric definitions
  - Decision matrices
- **Use lists** for:
  - Features
  - Use cases
  - Best practices
  - Steps in a process
- **Use mermaid diagrams** for:
  - Data pipeline flows
  - Architecture patterns
  - Decision trees

### 6. AWS-Specific Guidelines
- **Service names** - Use official AWS service names (e.g., "Amazon Kinesis Data Streams", not just "Kinesis")
- **Pricing notes** - Include when relevant for exam (On-Demand vs Provisioned, Serverless, etc.)
- **Integration points** - Show how services work together in data pipelines
- **Security** - Include security best practices (IAM, VPC, encryption)
- **Limits and quotas** - Note important service limits

### 7. Content Accuracy
- **Verify technical details** - Ensure accuracy of service capabilities
- **Current information** - AWS services evolve; note if information may be outdated
- **No speculation** - Only include confirmed features and capabilities
- **Cite sources** - Add AWS documentation links when helpful

### 8. Learning Optimization
- **Spaced repetition friendly** - Structure for easy review
- **Progressive disclosure** - Start with overview, then details
- **Memory aids** - Use mnemonics, acronyms, comparisons
- **Visual learning** - Use tables, mermaid diagrams, and formatted text for visual scanning
- **Active recall** - Frame information as questions when appropriate

### 9. File Management
- **Don't create redundant files** - Consolidate related topics
- **Use descriptive filenames** - kebab-case, clear purpose (e.g., `amazon-kinesis-streams.md`)
- **Organize in folders** - Place files in appropriate folders: analytics/, databases/, storage/, compute/, integration/, migration/, networking/, security/, management/, developer-tools/, guides/
- **Keep guides/TEMPLATE.md updated** - Reflect any structural changes
- **Maintain README.md** - **See Rule 0.5** - MUST update after every content change
- **Update guides/cheat-sheet.md** - Add new concepts to quick reference

### 10. Autonomous Content Reorganization `#important`

**You HAVE PERMISSION to reorganize notes proactively** when it improves clarity and structure.

**Current Folder Structure:**
- `analytics/` - Streaming, ETL, querying, BI services (10 files)
- `databases/` - Relational, NoSQL, graph, warehouse (8 files)
- `storage/` - Object, block, file storage (4 files)
- `compute/` - EC2, Lambda, Batch, containers (7 files)
- `integration/` - Messaging, orchestration, APIs (8 files)
- `migration/` - Database & data transfer services (6 files)
- `networking/` - VPC, connectivity (4 files)
- `security/` - IAM, encryption, protection (5 files)
- `management/` - Monitoring, governance, IaC, cost, ML (9 files)
- `developer-tools/` - Dev tools, CI/CD (2 files)
- `guides/` - Study resources (4 files: study-guide.md, cheat-sheet.md, extras.md, TEMPLATE.md)

#### When to Reorganize (Do it proactively)

**Create new note files when:**
- A topic within a note grows beyond 200 lines and deserves its own file
- New AWS service/concept needs dedicated coverage
- Multiple files reference the same complex concept repeatedly

**Split existing notes when:**
- File exceeds 500 lines
- Contains 3+ distinct major topics
- Difficult to navigate or find specific information

**Move content between notes when:**
- Content is in wrong file based on topic
- Better logical grouping improves learning flow
- Reduces duplication across files

#### Reorganization Process

**For MINOR changes (no new files):**
1. **Just do it** - Move content, update cross-references
2. Update README.md (Rule 0.5)
3. Inform user of changes

**For MAJOR changes (new files, renames, splits):**
1. **Announce intent first**
2. Execute the reorganization
3. **Ensure no content loss**
4. **Update all cross-references** - Fix links in all affected files
5. **Update README.md** - Add new files to Structure section
6. **Update cheat-sheet.md** - Adjust references if needed
7. **Summarize changes** - List all files created/renamed/modified

#### Required Actions After Reorganization
- [ ] Search and replace all cross-reference links (use Grep tool)
- [ ] Update "Related Topics" sections in all affected files (use ../folder/ for cross-folder links)
- [ ] Update README.md Structure section
- [ ] Update README.md stats (line count, file count)
- [ ] Verify no broken links remain
- [ ] Ensure files are in correct folders

## Content Priorities (High to Low)

### Must Include (Critical for Exam - DEA-C01)
1. Service selection criteria ("When to use X vs Y")
2. Data ingestion patterns (streaming vs batch)
3. ETL/ELT pipeline design
4. Data storage selection (S3 vs Redshift vs DynamoDB vs RDS)
5. Cost optimization strategies
6. Security best practices (IAM, encryption, VPC)
7. Data quality and governance
8. Monitoring and troubleshooting
9. Performance optimization

### Should Include (Important but Secondary)
1. Service features and capabilities
2. Integration patterns between services
3. CLI commands and configuration
4. Architecture patterns
5. Best practices

### Nice to Have (If Space Permits)
1. Historical context
2. Alternative approaches
3. Advanced use cases
4. Detailed architecture diagrams

## Exam Domains (DEA-C01)

| Domain | Weight | Focus Areas |
|--------|--------|-------------|
| **Domain 1: Data Ingestion and Transformation** | 34% | Kinesis, Glue, EMR, MSK, Lambda, Batch, Step Functions |
| **Domain 2: Data Store Management** | 26% | S3, RDS, DynamoDB, Redshift, OpenSearch, Lake Formation |
| **Domain 3: Data Operations and Support** | 22% | CloudWatch, CloudTrail, EventBridge, MWAA, CI/CD |
| **Domain 4: Data Security and Governance** | 18% | IAM, KMS, VPC, Lake Formation, Macie |

## Response Pattern for User Queries

### When user asks: "Add notes about [keyword]"
1. Read existing related files
2. Determine best location for content **and appropriate folder**
3. Check if reorganization needed (Rule 10)
4. Create or update appropriate file(s) in correct folder
5. Add cross-references (use ../folder/ for cross-folder links)
6. **MANDATORY: Count lines and exam tips, update README.md (Rule 0.5)**
7. Update guides/cheat-sheet.md if needed
8. Confirm changes to user with file locations and updated stats

### When user asks: "Explain [concept]"
1. Check if concept exists in notes
2. If not, ask where to add it
3. Provide brief, exam-focused explanation
4. Add to appropriate file
5. Use examples and comparisons

## Tags Reference

- `#core` - Core exam topic (must know)
- `#exam-tip` - Exam-specific insight or common question
- `#hands-on` - Requires hands-on practice
- `#gotcha` - Common mistake or pitfall
- `#important` - High priority for exam success

## Quality Checklist

Before finalizing any note update, ensure:
- [ ] Brief and scannable (no walls of text)
- [ ] Tagged appropriately
- [ ] Cross-references added
- [ ] Examples included (if relevant)
- [ ] Exam tips highlighted
- [ ] Tables used for comparisons
- [ ] Code blocks for technical content
- [ ] Mermaid diagrams for complex flows
- [ ] **README.md updated (MANDATORY - see Rule 0.5)**
- [ ] cheat-sheet.md updated (if new concept)
- [ ] No duplicate content across files
- [ ] Markdown formatted correctly
- [ ] **File organization optimal (Rule 10)** - No files >500 lines

---

**Remember:** The goal is to help the user pass the AWS Data Engineer Associate exam efficiently. Every piece of content should serve that purpose.
