const { Client, Users, Databases, ID, Query } = require('node-appwrite');

module.exports = async function (req, res) {
  const client = new Client()
    .setEndpoint(process.env.APPWRITE_FUNCTION_API_ENDPOINT)
    .setProject(process.env.APPWRITE_FUNCTION_PROJECT_ID)
    .setKey(process.env.ARTX_API_KEY);

  const users = new Users(client);
  const databases = new Databases(client);

  let payload = {};
  try {
    payload = typeof req.body === 'string' ? JSON.parse(req.body) : req.body || {};
  } catch (e) {
    return res.json({ error: 'Invalid JSON' }, 400);
  }

  const callerId = req.variables?.APPWRITE_FUNCTION_USER_ID;
  if (!callerId) return res.json({ error: 'Unauthorized' }, 401);

  try {
    let callerDoc;
    try {
      callerDoc = await databases.getDocument('6b0d839a00130119e55e', 'User', callerId);
    } catch (e) {
      return res.json({ error: 'Forbidden: User profile not found' }, 403);
    }

    if (callerDoc.role !== 'admin') return res.json({ error: 'Forbidden: Admin access required' }, 403);

    const { action, email, password, userId } = payload;

    if (action === 'createUser') {
      if (!email || !password) return res.json({ error: 'Email/Password required' }, 400);
      const newUser = await users.create(ID.unique(), email, undefined, password, email.split('@')[0]);
      await databases.createDocument('6b0d839a00130119e55e', 'User', newUser.$id, { isActive: true, role: 'customer' });
      return res.json({ success: true, userId: newUser.$id });
    }

    if (action === 'toggleUser') {
      if (!userId) return res.json({ error: 'UserId required' }, 400);
      const doc = await databases.getDocument('6b0d839a00130119e55e', 'User', userId);
      await databases.updateDocument('6b0d839a00130119e55e', 'User', userId, { isActive: !doc.isActive });
      return res.json({ success: true });
    }

    if (action === 'deleteUser') {
      if (!userId) return res.json({ error: 'UserId required' }, 400);
      await databases.deleteDocument('6b0d839a00130119e55e', 'User', userId);
      await users.delete(userId);
      return res.json({ success: true });
    }

    if (action === 'getAllUsers') {
      const allDocs = await databases.listDocuments('6b0d839a00130119e55e', 'User', [Query.limit(100)]);
      return res.json({ success: true, users: allDocs.documents });
    }

    return res.json({ error: 'Unknown action' }, 400);
  } catch (e) {
    return res.json({ error: e.message }, 500);
  }
};
