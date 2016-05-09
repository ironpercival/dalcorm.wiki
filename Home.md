# Usage Example

Define some entity class:

    [DalcDbTableName("accounts")]
    public class Account {
        [DalcDbFieldName("id")]
        public int Id { get; set; }

        [DalcDbFieldName("username")]
        public string Username { get; set; }

        [DalcDbFieldName("email")]
        public string Email{ get; set; }

        ....
    }

Then, use your DataRowDalcMapper normally, but invoke extension methods for Load/Add/Update/Delete:

    DataRowDalcMapper dmMgr = ... //for instance, get DataRowDalcMapper component through IoC etc.
    int accountId = ... //assume some account ID (primary key)
    Account a = DbMgr.LoadEntity<Account>(accountId);
    a.Email = "newemail@dalcorm.com";
    DbMgr.UpdateEntity(a);
  