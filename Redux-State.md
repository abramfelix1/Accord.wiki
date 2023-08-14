
`state = {`
  `// User session details`
  `session: {`
    `user: {`
      `... // user details`
    `}`
  `},`

  `// Details for each server`
  `Servers: {`
    `serverId: {`
      `... // server details`
      
      `// Channels within a server`
      `channels: {`
        `messages: {`
          `...`
        `}`
      `},`

      `// Members of a server`
      `members: {`
        `...`
      `}`
    `}`
  `}`
`};`