# ADK Agent Examples

This repository contains examples of three different agent types built using the Google Agent Development Kit (ADK). These examples demonstrate how to create and orchestrate different types of agents to accomplish complex tasks.

## Agent Types

This repository showcases the following agent types:

*   **Looping Agents:** These agents are designed to run in a loop, iteratively refining a result until a specific condition is met.
*   **Parallel Agents:** These agents are designed to run multiple sub-agents concurrently, allowing for parallel processing of tasks.
*   **Sequential Agents:** These agents are designed to run a series of sub-agents in a specific order, with the output of one agent serving as the input for the next.

For more information on the Google Agent Development Kit, please refer to the [official documentation](https://google.github.io/adk-docs/).

## Looping Agents

The `loopingagents.txt` file contains an example of a looping agent that iteratively refines a document until it meets a certain quality standard. The agent uses a critic to provide feedback on the document, and a refiner to apply the feedback. The loop continues until the critic is satisfied with the document.

## Parallel Agents

The `parallelagents.txt` file contains an example of a parallel agent that performs a stock analysis. The agent uses two sub-agents, one for fundamental analysis and one for technical analysis, to analyze the stock in parallel. The results of the two analyses are then combined to provide a comprehensive stock analysis report.

## Sequential Agents

The `sequenceagents.txt` file contains an example of a sequential agent that writes, reviews, and refactors code. The agent uses three sub-agents: a writer to write the initial code, a reviewer to provide feedback on the code, and a refactorer to apply the feedback and improve the code.

## How to Use the Examples

To run these examples, you will need to have Python and the Google Agent Development Kit (ADK) installed.

### Installation

1.  **Install the ADK:**
    ```bash
    pip install google-adk
    ```

### Running the Agents

1.  **Rename the Files:** The agent examples are provided in `.txt` files. To use them, you must first rename the file you want to use to have a `.py` extension. For example:
    ```bash
    mv loopingagents.txt looping_agent_example.py
    ```

2.  **Add a Runner:** The files define the agent logic, but to execute them, you need to add a "runner" script. This involves writing a small amount of code to initialize and run the `root_agent` defined in each file.

    You can learn how to set up and run agents by following the official [ADK Quickstart Guide](https://google.github.io/adk-docs/get-started/quickstart/). The quickstart provides a complete example of how to write the runner code that can be adapted for the agents in this repository.
