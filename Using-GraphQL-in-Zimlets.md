# TODO

```js
import gql from 'graphql-tag';
import { graphql } from 'react-apollo';

@graphql(gql`
  query AccountInfo {
    accountInfo {
      id
      prefs {
        zimbraPrefGroupMailBy
      }
    }
  }
`)
class MyClass extends Component {
  render({ data }) {
    const { loading, error, accountInfo } = data;
    return loading ? (
      'Account Info Loading...'
    ) : error ? (
      `Account Info ERROR: ${error}`
    ) : (
      <div>Some data from accountInfo: {accountInfo.prefs.zimbraPrefGroupMailBy}
    );
  }
}
```