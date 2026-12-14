# Agent Backend Database Setup

This guide creates the PostgreSQL database and tables required by the agent backend.

## 1. Create the database

Run the following commands in your `psql` session to create the database and connect to it:

```sql
CREATE DATABASE agent_memory;
\c agent_memory
```

The `\c` command connects your `psql` session to the newly created `agent_memory` database. Run the remaining SQL commands after connecting to this database.

## 2. Create the conversations table

This table stores session metadata and links messages to a specific conversation.

```sql
CREATE TABLE conversations (
    id BIGSERIAL PRIMARY KEY,
    session_id UUID NOT NULL UNIQUE,
    user_id VARCHAR(255) NOT NULL,
    started_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    ended_at TIMESTAMP WITH TIME ZONE,
    metadata JSONB DEFAULT '{}'::jsonb
);
```

## 3. Create the messages table

This table stores each message's role (`user`, `assistant`, `system`, or `tool`) and content.

```sql
CREATE TABLE messages (
    id BIGSERIAL PRIMARY KEY,
    conversation_id BIGINT NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    role VARCHAR(50) NOT NULL CHECK (role IN ('user', 'assistant', 'system', 'tool')),
    content TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    metadata JSONB DEFAULT '{}'::jsonb
);
```

## 4. Create the task_checkpoints table

This table enables agent state persistence so the agent can resume interrupted tasks.

```sql
CREATE TABLE task_checkpoints (
    id BIGSERIAL PRIMARY KEY,
    conversation_id BIGINT REFERENCES conversations(id) ON DELETE CASCADE,
    task_name VARCHAR(255) NOT NULL,
    status VARCHAR(50) NOT NULL CHECK (status IN ('pending', 'in_progress', 'completed', 'failed')),
    checkpoint_data JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
```

## 5. Add the unique constraint for ON CONFLICT

The application uses `ON CONFLICT`, which requires a matching unique constraint. Run this command in your `psql` session:

```sql
ALTER TABLE task_checkpoints
ADD CONSTRAINT unique_conversation_task
UNIQUE (conversation_id, task_name);
```
