# .debug([options]) => String
```js
console.log(wrapper.debug());
console.log(wrapper.debug({ ignoreProps: true }));
console.log(wrapper.debug({ verbose: true }));
```
https://airbnb.io/enzyme/docs/api/ShallowWrapper/debug.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/debug.html

# .exists([selector]) => Boolean #fix

```jsx
expect(wrapper.exists('.foo-class')).toBe(true);
expect(wrapper.find('.bar-class').exists()).toBe(false);
```
https://airbnb.io/enzyme/docs/api/ShallowWrapper/exists.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/exists.html

# .find(selector) => ShallowWrapper
# .find(selector) => ReactWrapper

```js
expect(wrapper.find(CommentBox).length).toEqual(1); // .toHaveLength(number)
expect(wrapper.find('li').length).toEqual(2);
expect(wrapper.find('.foo').length).toEqual(1);
expect(wrapper.find('#bar').length).toEqual(1);
expect(wrapper.find('[htmlFor="checkbox"]').length).toEqual(1);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/find.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/find.html

# .mount() => Self

```js
const wrapper = mount(<Foo id="foo" />);

wrapper.mount();
```

https://airbnb.io/enzyme/docs/api/ReactWrapper/mount.html

# .prop(key) => Any

```js
expect(wrapper.prop('includedProp')).toEqual('Success!');

const validInput = 1;
wrapper.find('ValidateNumberInputComponent').prop('onChangeHandler')(validInput);
expect(wrapper.state('number')).toEqual(number);

const invalidInput = 'invalid input';
wrapper.find('ValidateNumberInputComponent').prop('onChangeHandler')(invalidInput);
expect(wrapper.state('number')).toEqual(0);
```

```js
console.log(wrapper.prop('includedProp'));
// "Success!"

console.log(wrapper.prop('excludedProp'));
// undefined

console.log(wrapper.instance().props.excludedProp);
// "I'm not included"

console.log(wrapper.instance().props);
// React 16.* - Uncaught TypeError: Cannot read property 'props' of null
```

```js
wrapper.find('textarea').simulate('change', {
  target: {value: 'new comment'}
});
wrapper.update();
expect(wrapper.find('textarea').prop('value')).toEqual('new comment');
```

```js
wrapper.update();
wrapper.find('form').simulate('submit');
wrapper.update();
expect(wrapper.find('textarea').prop('value')).toEqual('');
```

```js
expect(wrapper.prop('foo')).toEqual(10);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/prop.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/prop.html

# .render() => CheerioWrapper

```js
expect(wrapper.render().text()).toContain('Comment 1');
```

```js
const wrapper = shallow(<Bar />);
// const wrapper = mount(<Bar />);

expect(wrapper.find('.in-foo').length).toEqual(0);
expect(wrapper.find(Foo).render().find('.in-foo').length).toEqual(1);
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/render.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/render.html

# .simulate(event[, mock]) => Self

```js
wrapper.find('textarea').simulate('change', {
  target: {value: 'new comment'}
});
wrapper.find('form').simulate('submit');
wrapper.find('.fetch-comments').simulate('click');
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/simulate.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/simulate.html

# .text() => String #fix

```js
expect(wrapper.text()).toEqual('foo');
```
https://airbnb.io/enzyme/docs/api/ShallowWrapper/text.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/text.html

# .unmount() => Self

```js
wrapper.unmount();
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/unmount.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/unmount.html

# .update() => Self

```js
wrapper.update();
```

https://airbnb.io/enzyme/docs/api/ShallowWrapper/update.html

https://airbnb.io/enzyme/docs/api/ReactWrapper/update.html

# Absolute Imports

```json
{
  "compilerOptions": {
    "baseUrl": "src"
  },
  "include": ["src"]
}
```