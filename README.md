# Upwork Cover Letter Generator Skill

An intelligent Claude Agent SDK skill that analyzes Upwork job posts, conducts research, and generates personalized cover letters based on your resume and portfolio.

## Features

- **Intelligent Job Analysis**: Extracts requirements, skills, and key priorities from job descriptions
- **Automated Research**: Searches official documentation, forums, and Stack Overflow for relevant insights
- **Personalized Generation**: Creates custom cover letters based on your actual experience
- **Portfolio Matching**: Identifies which of your projects best demonstrate the required skills
- **Best Practices**: Incorporates proven Upwork cover letter strategies that get responses
- **Research Summary**: Provides detailed insights gathered during the research phase

## Quick Start

### 1. Installation

#### Option A: Use with Claude Code (Recommended)

1. Clone this repository:
```bash
git clone https://github.com/SultanCodes/Cover-Letter-Generator-Skill.git
cd Cover-Letter-Generator-Skill
```

2. Add it to your Claude Code skills directory:
```bash
# Create skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Link or copy this skill
ln -s "$(pwd)" ~/.claude/skills/upwork-cover-letter
# OR copy it
cp -r . ~/.claude/skills/upwork-cover-letter
```

3. Restart Claude Code or reload skills

#### Option B: Use as Standalone

Simply use the skill directly with Claude in any conversation by referencing the handler.md file.

### 2. Setup Your Profile

**This is the most important step!** The quality of your generated cover letters depends entirely on how well you fill out these files.

#### a. Fill in Your Resume

Edit `data/resume.md` with your actual information:

```bash
# Use your preferred text editor
nano data/resume.md
# or
code data/resume.md
```

**Key sections to complete**:
- Professional summary
- Technical skills (be specific about proficiency levels)
- Work experience with metrics and achievements
- Certifications and education
- Soft skills and availability

#### b. Document Your Portfolio

Edit `data/portfolio.md` with your best projects:

```bash
nano data/portfolio.md
```

**For each project include**:
- Clear problem statement
- Your solution and approach
- Technologies used
- Measurable results (metrics!)
- Client testimonials if available
- Links to live projects or case studies

**Pro tip**: Document 5-10 diverse projects that showcase different skills. This gives the AI more options to match with job requirements.

#### c. Review Best Practices

The `data/best-practices.md` file is pre-filled with research-backed strategies. You can customize it based on your own experience with what works.

### 3. Usage

#### Method 1: Using the Skill Command (Claude Code)

Once installed, invoke the skill with:

```
/upwork-cover-letter

[Paste your Upwork job description here]
```

#### Method 2: Direct Conversation

Start a conversation with Claude and paste:

```
I have an Upwork job post I'd like to respond to. Please analyze it, conduct research, and generate a cover letter based on my resume at data/resume.md and portfolio at data/portfolio.md, following the best practices in data/best-practices.md.

Job Description:
[Paste job description here]
```

#### Method 3: From File

If you've saved a job description to a file:

```
/upwork-cover-letter

Please read the job description from job-posts/current-job.txt and generate a cover letter.
```

## What You'll Get

When you use this skill, it will provide:

### 1. Generated Cover Letter
A ready-to-use, personalized cover letter (150-300 words) that:
- Opens with a strong, specific hook
- Highlights your most relevant experience
- References appropriate portfolio projects
- Demonstrates domain expertise through research insights
- Follows Upwork best practices
- Includes a clear call to action

### 2. Job Analysis
- **Key Requirements**: Extracted from job description
- **Critical Skills**: Technologies and competencies emphasized
- **Client Priorities**: What seems most important
- **Match Score**: How well you fit (X/10 with explanation)

### 3. Research Insights
- **Technology Research**: Key findings from official docs
- **Industry Context**: Market trends and best practices
- **Common Challenges**: Known issues in this domain
- **Competitive Edge**: How to stand out

### 4. Portfolio Matches
- **Relevant Projects**: Which ones to highlight
- **Skills Demonstrated**: How past work aligns
- **Suggested Attachments**: What to include with your proposal

### 5. Recommendations
- **Strengths**: What makes this a strong application
- **Gaps**: Any missing skills (and how to address them)
- **Pricing Guidance**: Rate suggestions based on project scope
- **Follow-up Questions**: Smart questions to ask the client

## Example

### Input (Job Description):

```
Looking for an experienced React developer to build a dashboard for our SaaS platform.
Need real-time data visualization, user authentication, and API integration.
Must have experience with TypeScript, REST APIs, and modern state management.
Timeline: 4-6 weeks. Budget: $3,000-$5,000.
```

### Output:

#### Generated Cover Letter

```
I've built 5 SaaS dashboards with real-time data visualization, including one for a
fintech company that now serves 10,000+ daily users with sub-second update times.

For your project, I'd use React with TypeScript for type safety, Recharts for the
visualizations, and React Query for efficient API state management. I'd implement
WebSocket connections for the real-time features to ensure instant data updates
without overwhelming your API.

Here's a similar dashboard I built: [portfolio link]. The client particularly valued
the "smooth performance even with thousands of data points" and we launched 1 week
ahead of schedule.

Your 4-6 week timeline is very achievable. I'm available 40 hours/week and can start
immediately. Should I prepare a detailed technical proposal with the architecture plan
for our first call?
```

#### Job Analysis
- **Match Score**: 9/10 - Strong technical alignment
- **Key Requirements**: React, TypeScript, real-time data, authentication, API integration
- **Critical Skills**: Modern state management, data visualization
- **Client Priorities**: Performance, timeliness, real-time capabilities

#### Research Summary
- **React Real-time Patterns**: WebSockets vs SSE vs polling trade-offs
- **TypeScript Best Practices**: For React applications in 2026
- **State Management**: React Query vs Zustand vs Redux for this use case
- **Dashboard Performance**: Virtualization for large datasets
- **[5 more research insights...]**

## Advanced Usage

### Saving Research for Future Use

You can save the research insights for reference:

```
Please save the research findings to research-cache/[job-category].md for future jobs in this category.
```

### Batch Processing Multiple Jobs

```
I have 5 job descriptions in the jobs/ folder. Please analyze each and generate cover letters.
```

### Customizing Tone

```
This client seems very casual and startup-focused. Please adjust the tone to be more
conversational and enthusiastic.
```

### A/B Testing

```
Please generate two versions of this cover letter - one emphasizing my technical depth,
and another emphasizing my speed and reliability.
```

## Configuration

### Customizing the Skill

You can modify `skill.json` to:
- Change the skill name/invocation
- Add/remove capabilities
- Adjust the instructions
- Modify the prompt template

### Adding Your Own Best Practices

As you learn what works for your niche:

1. Edit `data/best-practices.md`
2. Add sections for your specific domain
3. Document patterns that get you responses
4. Update success metrics

## Tips for Best Results

### 1. Keep Your Profile Updated
- Update your resume after completing major projects
- Add new portfolio items regularly
- Note which proposals worked and why

### 2. Be Specific in Your Resume
- Use metrics and outcomes, not just responsibilities
- List specific technologies, not just "web development"
- Include your actual availability and preferences

### 3. Quality Over Quantity in Portfolio
- 5 great projects > 20 mediocre ones
- Focus on results and client satisfaction
- Update project outcomes if they change

### 4. Iterate on Your Best Practices
- Track your proposal success rate
- Note what clients respond to
- Update templates based on learnings

### 5. Use the Research Insights
- Don't just send the cover letter
- Review the research to prepare for interviews
- Use insights to ask smart questions

## Troubleshooting

### "Cover letters are too generic"
**Solution**: Your resume and portfolio need more specific details, metrics, and concrete examples.

### "Not matching my voice"
**Solution**: Add more of your actual writing to the best-practices.md file, including examples of proposals that worked.

### "Research isn't relevant"
**Solution**: The job description might be vague. Try adding more context about the client's industry or needs.

### "Match scores are always low"
**Solution**: You might be applying to jobs outside your expertise. The tool is being honest about fit.

### "Cover letters are too long"
**Solution**: Your portfolio might have too many projects. Focus on your top 5-7 most impressive ones.

## File Structure

```
Cover-Letter-Generator-Skill/
├── skill.json                 # Skill configuration
├── handler.md                 # Main skill logic and instructions
├── README.md                  # This file
├── data/
│   ├── resume.md             # Your resume (FILL THIS OUT)
│   ├── portfolio.md          # Your portfolio (FILL THIS OUT)
│   └── best-practices.md     # Cover letter strategies
├── examples/
│   ├── example-job-post.txt  # Sample job description
│   └── example-output.md     # Sample generated output
└── research-cache/           # Optional: saved research (gitignored)
```

## Privacy & Security

- **Local Only**: All your data stays on your machine
- **No Uploads**: Resume and portfolio are never sent anywhere except as context to Claude
- **Git Safety**: Add `research-cache/` and any sensitive files to `.gitignore`
- **API Keys**: Research uses Claude's web search - no additional keys needed

## Best Practices for Git

The `.gitignore` includes:
- `research-cache/` - Cached research data
- `job-posts/` - Where you might save job descriptions
- `generated/` - Where you might save generated cover letters

**What to commit**:
- Your filled-out resume.md and portfolio.md (if comfortable)
- Customizations to best-practices.md
- Any improvements to the skill itself

**What NOT to commit**:
- Specific job descriptions you're applying to
- Generated cover letters
- Research cache
- Any sensitive client information

## Contributing

Found a cover letter strategy that works great? Improved the research logic? PRs welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## Roadmap

Future enhancements:
- [ ] Multi-language support
- [ ] Integration with Upwork API to fetch jobs
- [ ] Success tracking dashboard
- [ ] A/B testing framework for proposals
- [ ] Industry-specific templates
- [ ] Client company research integration
- [ ] Proposal follow-up suggestions

## License

MIT License - feel free to use, modify, and distribute

## Support

- **Issues**: https://github.com/SultanCodes/Cover-Letter-Generator-Skill/issues
- **Discussions**: https://github.com/SultanCodes/Cover-Letter-Generator-Skill/discussions

## Acknowledgments

Built using the [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk)

## Version History

- **1.0.0** (2026-02-10): Initial release
  - Job analysis and requirement extraction
  - Automated research with WebSearch and WebFetch
  - Resume and portfolio integration
  - Cover letter generation with best practices
  - Comprehensive output with insights

---

**Ready to get more Upwork responses?** Start by filling out your `data/resume.md` and `data/portfolio.md` files!
